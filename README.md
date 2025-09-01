# Ansible playbook for creating VPN-server on public AWS EC-2

This playbook installs wireguard and all the requirements on dynamically provisioned public EC-2. Creates automatically peer's config and configures dns-splitting to let peers communicate directly with AWS Route53 resolver

## Related documentation
[Installing wireguard on EC-2](https://dev.to/gabrieltetzner/setting-up-a-vpn-with-wireguard-server-on-aws-ec2-4a49)
[Installing wireguard on EC-2](https://medium.com/@bertrandoubida/setting-up-wireguard-on-aws-ec2-4a1dac83a112)
[Wireguard doc](https://www.wireguard.com/)
[Ansible](https://docs.ansible.com/)

## Requirements
- AWS account set up
- Public EC-2, that you plan to be used as a VPN - server
- Ansible installation to run playbooks
- Wireguard client installed to test your connection as a client

## Folder descriptions
### Common
- **Inventory** folder contains host definitions and variables use for specific group. In this example, *aws_ec2.yaml* uses dynamic provisioning, so that you do not need to define public ip each time for new host deployed (uses tag approach, for each *Role=vpn* tag, EC2 will be used for playbook run).
*peers.yaml* and *server.yaml* contain required variables to set everything up. You will need to generate and fill in private/public keys for peer and server side.
Also you can adjust used ip's, if you want
- **Roles** folder contains role objects, that runs the process.
- **peers.yaml** located in inventories/aws/group_vars/vpn allows you to create multiple supportive peers configurations

## How it works
Playbook, according to variables set up, installs wireguard, resolvconf, dnsmasq on the server. As a result you get the following:

- **Wireguard** itself with wg0.conf generated + peer config for each defined in inventories/aws/group_vars/vpn/peers.yaml
- **dnsmasq** to forward all DNS request coming from VPN-client to AWS Route53 resolver. When you have any peering connection inside your VPC configured (let's say, Mongo Atlas), by default you client will probably resolve all the connection strings to Mongo with publicIP of non-AWS DNS resolver. Passing clients DNS-requests through specific rule (dnsmasq will redirect all DNS request to Amazon Route53 resolver), you will have no problem connecting to you peered instances inside chosen VPC
- All the required iptables rules, needed for DNS redirection and wireguard

## Usage

```bash
# run dryrun playbook
ansible-playbook -i inventories/aws main.yaml --check --diff

# run playbook
ansible-playbook -i inventories/aws main.yaml --check --diff

# run playbook if you use encrypted values via ansible-playbook
ansible-playbook -i inventories/aws main.yaml --check --diff --ask-vault-pass
```
