# Lab setup checklist

## Control node
- RHEL 9.6 VM
- Python 3 available
- Ansible installed from a trusted, supported source
- Git installed
- SSH client available

## Managed nodes
- RHEL 10 and Ubuntu VMs
- Network reachability from control node
- SSH service running
- Dedicated automation user exists
- Public key from control node installed in that user's `authorized_keys`
- User has only the sudo privileges needed for the lab

## Connectivity checks
```bash
ansible --version
ssh ansible@192.0.2.20
ssh ansible@192.0.2.30
```

After configuring `inventory/lab.ini` locally:
```bash
ansible all -i inventory/lab.ini -m ansible.builtin.ping
```

The Ansible `ping` module tests Ansible connectivity and Python availability; it is not an ICMP ping.
