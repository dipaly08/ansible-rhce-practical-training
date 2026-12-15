# Class 12 — Roles, Ansible Vault, Collections and Capstone

## Learning objectives
- Understand role directory structure and reusability.
- Encrypt sensitive variables with Ansible Vault.
- Understand collections and FQCNs.
- Complete a multi-host automation capstone.

## Theory
Roles organise tasks, handlers, variables, files, templates and metadata into reusable units. They help separate a large automation project into manageable components.

Ansible Vault encrypts sensitive data such as passwords and API credentials. Vault protects data at rest in the repository; it does not make it safe to expose the Vault password. Never commit the Vault password file or plaintext secrets.

Collections package modules, plugins, roles and documentation. Use fully qualified collection names and install collections only from trusted sources approved for your environment.

## Role structure
```text
roles/
└── baseline/
    ├── defaults/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    └── handlers/
        └── main.yml
```

Example `roles/baseline/defaults/main.yml`:
```yaml
---
baseline_directory: /opt/ansible-baseline
```

Example `roles/baseline/tasks/main.yml`:
```yaml
---
- name: Create baseline directory
  become: true
  ansible.builtin.file:
    path: "{{ baseline_directory }}"
    state: directory
    mode: "0755"
```

Example role playbook:
```yaml
---
- name: Apply baseline role
  hosts: linux
  roles:
    - baseline
```

## Vault practical
Create an encrypted variable file interactively:
```bash
ansible-vault create group_vars/linux/vault.yml
```
Edit later:
```bash
ansible-vault edit group_vars/linux/vault.yml
```
Run a playbook that uses Vault-encrypted data:
```bash
ansible-playbook -i inventory/lab.ini site.yml --ask-vault-pass
```
Do not put the password on the command line or commit a password file.

## Capstone project
Build a lab baseline automation project that:
1. Targets RHEL 10 and Ubuntu through inventory groups.
2. Gathers facts and reports OS details.
3. Creates a standard lab directory.
4. Creates a dedicated non-privileged lab account.
5. Installs a small set of approved packages using OS-aware names.
6. Deploys a templated MOTD.
7. Uses a role for reusable baseline tasks.
8. Stores any required secret in Ansible Vault.
9. Runs syntax check, check mode and a real test run.
10. Documents test results and limitations.

## Suggested validation
```bash
ansible-playbook -i inventory/lab.ini site.yml --syntax-check
ansible-playbook -i inventory/lab.ini site.yml --check
ansible-playbook -i inventory/lab.ini site.yml --ask-vault-pass
```

## Knowledge check
1. What belongs in role defaults?
2. What does Vault encrypt?
3. Why is a Vault password not safe to commit?
4. What is a collection?

## Troubleshooting
- Role not found: verify `roles/` location or configured `roles_path`.
- Vault decryption failure: check correct password and file integrity.
- Collection module not found: verify collection installation and FQCN.
