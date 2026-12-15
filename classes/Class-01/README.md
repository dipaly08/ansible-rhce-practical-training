# Class 01 — Ansible Introduction and Architecture

## Learning objectives
- Explain configuration management and automation.
- Identify the control node, managed nodes, inventory, modules, tasks, plays and playbooks.
- Understand agentless operation over SSH for Linux hosts.
- Describe idempotency and why it matters.

## Theory
Ansible is an automation engine used to configure systems, deploy applications and orchestrate operational tasks. The control node runs Ansible. Managed nodes receive tasks remotely, commonly through SSH on Linux. Ansible generally does not require a persistent agent on each managed Linux host.

A **module** performs one unit of work, such as installing a package or creating a file. A **task** invokes a module. A **play** maps tasks to a group of hosts. A **playbook** is a YAML file containing one or more plays. An **inventory** identifies the hosts and groups Ansible manages.

**Idempotency** means that running the same desired-state task repeatedly should leave the system in the same desired state. For example, ensuring a package is installed should not reinstall it every time if it is already present.

## Architecture
1. The operator runs `ansible` or `ansible-playbook` on the control node.
2. Ansible reads configuration and inventory.
3. It connects to selected managed nodes, normally through SSH.
4. It executes modules and gathers results.
5. It reports changed, ok, failed or unreachable status.

## Practical lab
On the control node:
```bash
ansible --version
ansible-config dump --only-changed
```
Create a temporary one-host inventory:
```ini
[lab]
rhel10 ansible_host=192.0.2.20 ansible_user=ansible
```
Test the host after SSH access has been configured:
```bash
ansible -i /path/to/lab.ini lab -m ansible.builtin.ping
```

Expected result: a JSON response containing `ping: pong`. Replace the documentation-only IP address with your lab VM address.

## Knowledge check
1. What is the control node?
2. What is the difference between a module and a playbook?
3. Why is idempotency useful?
4. Does Ansible require a persistent Linux agent for normal SSH-based management?

## Troubleshooting
- `UNREACHABLE`: check routing, firewall, SSH service, username and key.
- Python-related module errors: verify Python availability on the managed node.
- Host key prompt: connect interactively once or manage known hosts securely; do not disable host key checking as a routine production fix.
