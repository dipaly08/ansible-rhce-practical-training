# Class 08 — Variables, Facts and Handlers

## Learning objectives
- Define and use variables.
- Gather system facts.
- Use handlers for change-triggered actions.
- Understand variable scope and precedence at a practical level.

## Theory
Variables make playbooks reusable. They can be defined in a play, inventory, group variables, host variables, role defaults and other supported locations. Ansible has a defined variable precedence system; avoid defining the same variable in many places.

Facts are system information gathered by Ansible, such as OS family, IP addresses, memory and mount information. A handler is triggered by `notify` when a task reports a change.

## Practical playbook
Save as `playbooks/variables-handler.yml`:
```yaml
---
- name: Configure a lab message of the day
  hosts: linux
  become: true
  vars:
    motd_message: "This system is managed by Ansible."
  tasks:
    - name: Show operating system facts
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} runs {{ ansible_distribution }}"

    - name: Deploy MOTD
      ansible.builtin.copy:
        dest: /etc/motd
        content: "{{ motd_message }}\\n"
        owner: root
        group: root
        mode: "0644"
      notify: Report MOTD update

  handlers:
    - name: Report MOTD update
      ansible.builtin.debug:
        msg: "MOTD changed on {{ inventory_hostname }}"
```

Run:
```bash
ansible-playbook -i inventory/lab.ini playbooks/variables-handler.yml --syntax-check
ansible-playbook -i inventory/lab.ini playbooks/variables-handler.yml
```

Inspect selected facts:
```bash
ansible linux -i inventory/lab.ini -m ansible.builtin.setup -a 'filter=ansible_os_family'
```

## Knowledge check
1. What are facts?
2. When does a handler run?
3. Why should variables have clear, descriptive names?

## Troubleshooting
- Fact undefined: ensure fact gathering is enabled or gather the required fact.
- Handler does not run: verify the notifying task changed and handler name matches.
