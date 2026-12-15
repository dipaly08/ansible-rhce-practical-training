# Class 10 — Tags, Delegation, Imports and Error Handling

## Learning objectives
- Run selected tasks using tags.
- Understand static imports and dynamic includes.
- Delegate a task to another host.
- Handle failures deliberately.

## Theory
Tags label plays or tasks so operators can select or skip portions of a playbook. `import_tasks` is a static import; `include_tasks` is a dynamic include. Delegation runs a task on another host using `delegate_to`. Error handling features such as `block`, `rescue` and `always` allow controlled recovery and cleanup.

## Practical playbook
Save as `playbooks/tags-error-handling.yml`:
```yaml
---
- name: Tags and error handling lab
  hosts: linux
  tasks:
    - name: Show pre-check
      ansible.builtin.debug:
        msg: "Pre-check completed"
      tags:
        - precheck

    - name: Demonstrate a controlled block
      block:
        - name: Run a harmless command
          ansible.builtin.command: /usr/bin/true
          changed_when: false
      rescue:
        - name: Report recovery path
          ansible.builtin.debug:
            msg: "A task in the block failed; rescue executed"
      always:
        - name: Report block completion
          ansible.builtin.debug:
            msg: "Block processing finished"
      tags:
        - validation
```

Run selected tags:
```bash
ansible-playbook -i inventory/lab.ini playbooks/tags-error-handling.yml --list-tasks
ansible-playbook -i inventory/lab.ini playbooks/tags-error-handling.yml --tags precheck
```

## Delegation example
```yaml
- name: Run a task from a selected managed host
  hosts: linux
  tasks:
    - name: Check a central lab endpoint from the control node
      ansible.builtin.command: getent hosts github.com
      delegate_to: localhost
      changed_when: false
      run_once: true
```

## Knowledge check
1. How do tags help during maintenance?
2. What is the difference between import and include?
3. What do `rescue` and `always` do?
4. What does `delegate_to` change?

## Troubleshooting
- Tag selection runs no tasks: inspect `--list-tags` and `--list-tasks`.
- Delegated task fails: check connectivity and required tools on the delegated host.
- Rescue not triggered: verify the task failure is not ignored.
