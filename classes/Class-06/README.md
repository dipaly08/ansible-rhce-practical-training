# Class 06 — YAML and Playbook Fundamentals

## Learning objectives
- Understand YAML indentation and data structures.
- Build plays, tasks and handlers.
- Validate and safely execute playbooks.
- Understand task ordering and idempotency.

## Theory
YAML uses indentation to express structure. Use spaces, not tabs. A playbook is a YAML document that usually begins with `---`. A play contains target hosts, optional privilege escalation and a list of tasks. Each task calls one module.

A handler is a task that runs only when notified by a changed task. It is commonly used to restart or reload a service after a configuration change.

## Practical playbook
Save as `playbooks/first-playbook.yml`:
```yaml
---
- name: First playbook
  hosts: linux
  gather_facts: true
  tasks:
    - name: Display target distribution
      ansible.builtin.debug:
        msg: "This host runs {{ ansible_distribution }} {{ ansible_distribution_version }}"

    - name: Create training directory
      become: true
      ansible.builtin.file:
        path: /opt/ansible-training
        state: directory
        mode: "0755"
```

Validate and run:
```bash
ansible-playbook -i inventory/lab.ini playbooks/first-playbook.yml --syntax-check
ansible-playbook -i inventory/lab.ini playbooks/first-playbook.yml --check
ansible-playbook -i inventory/lab.ini playbooks/first-playbook.yml
```

## YAML tips
- Indent consistently (commonly two spaces).
- Put a colon after mapping keys.
- Quote strings that could be interpreted as booleans or numbers.
- Use `{{ variable_name }}` to reference Jinja2 expressions in values.

## Knowledge check
1. What does `hosts` select?
2. What is `gather_facts`?
3. What does `--syntax-check` verify, and what does it not verify?

## Troubleshooting
- YAML parser errors: inspect indentation and colons.
- Undefined variable: verify spelling and variable scope.
- Syntax valid but task fails: inspect runtime output and managed-node state.
