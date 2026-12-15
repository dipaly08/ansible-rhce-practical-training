# Class 04 — Ansible Ad-hoc Commands

## Learning objectives
- Run one-off tasks without writing a playbook.
- Select hosts and groups.
- Use common command-line options safely.
- Interpret Ansible output.

## Theory
An ad-hoc command is a one-time Ansible invocation. It is useful for quick checks and simple operational actions. For repeatable or multi-step configuration, prefer a playbook.

General syntax:
```bash
ansible <pattern> -i <inventory> -m <module> -a "<module arguments>"
```
Common options include `-b` (become), `-K` (ask for become password), `-u` (remote user), `-f` (forks) and `-o` (one-line output).

## Practical examples
```bash
# Check managed-node connectivity
ansible all -i inventory/lab.ini -m ansible.builtin.ping

# Gather distribution facts
ansible linux -i inventory/lab.ini -m ansible.builtin.setup -a 'filter=ansible_distribution*'

# Check uptime
ansible all -i inventory/lab.ini -m ansible.builtin.command -a 'uptime'

# Check disk space
ansible all -i inventory/lab.ini -m ansible.builtin.command -a 'df -h'

# Check service status (may require privilege depending on system)
ansible redhat -i inventory/lab.ini -b -m ansible.builtin.service -a 'name=sshd state=started'
```

## Important distinction
Use `command` for simple commands that do not require shell features. Use `shell` only when shell operators, pipes, redirects or environment expansion are genuinely required. Prefer purpose-built Ansible modules when available.

## Knowledge check
1. When is an ad-hoc command appropriate?
2. What does `-b` do?
3. Why is `command` generally safer than `shell`?

## Troubleshooting
- `No hosts matched`: check inventory path and host pattern.
- `Missing sudo password`: use an approved become method or `-K` in a lab.
- `FAILED`: inspect module arguments and permissions.
