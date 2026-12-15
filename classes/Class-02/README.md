# Class 02 — Ansible Installation and Configuration

## Learning objectives
- Understand installation choices for the control node.
- Verify Ansible and Python versions.
- Understand `ansible.cfg` precedence and common settings.
- Keep configuration reproducible.

## Theory
Ansible is installed on the control node, not normally on every SSH-managed Linux host. Installation methods depend on OS version, repository availability and organisational policy. On RHEL, use an approved Red Hat repository or an organisation-approved package source. On Ubuntu, use a supported Ubuntu package source or an approved Python environment. Do not mix system Python packages and pip packages without understanding the consequences.

The main configuration file can be located in the current project directory, the user's home directory, or a system-wide location. Ansible uses the first applicable configuration file according to its configuration search order. Project-local configuration is useful for repeatable labs.

## Practical lab
Verify:
```bash
python3 --version
ansible --version
ansible-config dump --only-changed
```
Create a project configuration by copying `ansible.cfg.example` to `ansible.cfg`:
```bash
cp ansible.cfg.example ansible.cfg
ansible --version
```
Check which configuration file is active in the `ansible --version` output.

## Example configuration
```ini
[defaults]
inventory = ./inventory/lab.ini
remote_user = ansible
host_key_checking = True
retry_files_enabled = False
interpreter_python = auto_silent
```

## Knowledge check
1. Where should Ansible be installed for a normal SSH-based lab?
2. Why use a project-local `ansible.cfg`?
3. Why should host key checking normally remain enabled?

## Troubleshooting
- `ansible: command not found`: verify installation and PATH.
- Wrong config file loaded: inspect `ansible --version`.
- Package unavailable: verify enabled repositories and OS support; do not assume a Red Hat subscription is present.
