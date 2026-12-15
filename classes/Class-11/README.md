# Class 11 — Jinja2 Templates and Configuration Deployment

## Learning objectives
- Understand Jinja2 expressions and template variables.
- Render configuration files from templates.
- Use templates with handlers.
- Validate configuration before applying risky changes.

## Theory
Ansible templates use Jinja2 syntax. `{{ variable }}` prints a value; `{% ... %}` controls template logic. Templates help generate configuration files consistently from host and group variables.

Do not template critical production configuration without backups, syntax validation, a rollback plan and change approval. This class is a suggested extension if it was not part of the instructor's original 12 classes.

## Template example
Create `templates/lab-motd.j2`:
```jinja2
Managed by Ansible
Host: {{ inventory_hostname }}
Operating system: {{ ansible_distribution }} {{ ansible_distribution_version }}
Environment: {{ environment_name | default('training') }}
```

## Practical playbook
Save as `playbooks/template-motd.yml`:
```yaml
---
- name: Deploy a templated lab MOTD
  hosts: linux
  become: true
  vars:
    environment_name: training
  tasks:
    - name: Deploy MOTD template
      ansible.builtin.template:
        src: ../templates/lab-motd.j2
        dest: /etc/motd
        owner: root
        group: root
        mode: "0644"
```

Create the template directory and file, then validate:
```bash
mkdir -p templates
ansible-playbook -i inventory/lab.ini playbooks/template-motd.yml --syntax-check
ansible-playbook -i inventory/lab.ini playbooks/template-motd.yml --check
```

## Knowledge check
1. What is the difference between `copy` and `template`?
2. What does the `default` filter do?
3. Why validate generated configuration before restarting a service?

## Troubleshooting
- Template not found: check path relative to the playbook and project layout.
- Undefined variable: define it or use a suitable default.
- Incorrect output: inspect rendered output in a safe test location before deploying.
