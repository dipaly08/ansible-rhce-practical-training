# Class 09 — Conditions, Loops and Registered Results

## Learning objectives
- Use `when` to conditionally run tasks.
- Repeat tasks with `loop`.
- Capture task output with `register`.
- Make decisions based on task results and facts.

## Theory
Conditions allow tasks to run only when an expression is true. Loops repeat a task for each item in a list. `register` stores a task result in a variable for later inspection or decision-making.

Use boolean expressions directly in `when`; do not wrap the entire condition in `{{ }}`.

## Practical playbook
Save as `playbooks/conditions-loops-register.yml`:
```yaml
---
- name: Conditions loops and registered results
  hosts: linux
  become: true
  vars:
    lab_packages:
      - curl
      - vim
  tasks:
    - name: Install packages on supported Linux hosts
      ansible.builtin.package:
        name: "{{ item }}"
        state: present
      loop: "{{ lab_packages }}"

    - name: Check a lab path
      ansible.builtin.stat:
        path: /etc/ssh/sshd_config
      register: ssh_config_check

    - name: Report SSH configuration presence
      ansible.builtin.debug:
        msg: "SSH configuration exists"
      when: ssh_config_check.stat.exists

    - name: Show OS family
      ansible.builtin.debug:
        var: ansible_os_family
      when: ansible_os_family == "RedHat"
```

## Practical variations
- Loop over users or directories in a list.
- Register the result of a service check and use its fields in a later task.
- Use `failed_when` only when you understand the command's return codes and expected output.

## Knowledge check
1. What does `when` do?
2. What is stored by `register`?
3. Why should `failed_when` be used carefully?

## Troubleshooting
- Condition always false: inspect facts and variable values with `debug`.
- Loop variable unexpected: check list structure and indentation.
- Registered variable undefined: ensure the registering task ran.
