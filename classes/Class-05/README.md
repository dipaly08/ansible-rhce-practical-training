# Class 05 — Ansible Modules and Common Administration Tasks

## Learning objectives
- Understand modules and fully qualified collection names (FQCNs).
- Use modules for users, groups, files, packages, services and commands.
- Prefer declarative modules over raw shell commands.

## Theory
Modules are the work units Ansible executes. Use FQCNs such as `ansible.builtin.copy` for clarity. A module accepts parameters and returns structured results. Many built-in modules are designed to be idempotent.

Common modules:
- `ansible.builtin.package`: package management across supported platforms.
- `ansible.builtin.service`: service state management.
- `ansible.builtin.user` and `group`: account management.
- `ansible.builtin.file`: files, directories and permissions.
- `ansible.builtin.copy`: copy content or files.
- `ansible.builtin.command`: execute a command without shell parsing.
- `ansible.builtin.debug`: display messages or variables.

## Practical playbook
Save as `playbooks/common-admin.yml`:
```yaml
---
- name: Common Linux administration
  hosts: linux
  become: true
  tasks:
    - name: Ensure lab group exists
      ansible.builtin.group:
        name: labops
        state: present

    - name: Ensure lab user exists
      ansible.builtin.user:
        name: labuser
        groups: labops
        append: true
        state: present

    - name: Create a lab directory
      ansible.builtin.file:
        path: /opt/ansible-lab
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Write a marker file
      ansible.builtin.copy:
        dest: /opt/ansible-lab/README.txt
        content: "Managed by Ansible. Lab use only.\\n"
        owner: root
        group: root
        mode: "0644"
```
Run:
```bash
ansible-playbook -i inventory/lab.ini playbooks/common-admin.yml --syntax-check
ansible-playbook -i inventory/lab.ini playbooks/common-admin.yml --check
ansible-playbook -i inventory/lab.ini playbooks/common-admin.yml
```

## Knowledge check
1. Why use `file` instead of `chmod` in a shell task?
2. What does `append: true` do for user groups?
3. Why quote file modes such as `"0755"`?

## Troubleshooting
- Package module cannot find a package: verify package name and configured repositories.
- Permission denied: check `become` and sudo policy.
- Different package names across distributions: use facts and conditional variables.
