# Ansible RHCE Practical Training Portfolio

A hands-on learning portfolio for Ansible automation across RHEL 9.6, RHEL 10, and Ubuntu lab virtual machines.

## Important
This is a structured self-study curriculum, not a verified copy of an instructor's official 12-class syllabus. Replace or reorder topics to match your actual course notes.

## Lab safety
- Use lab VMs and test inventories only.
- Do not commit company IP addresses, hostnames, credentials, SSH private keys, access tokens, license files, or confidential scripts.
- Keep secrets in Ansible Vault; never store Vault passwords in Git.
- Review `git status` and staged changes before every commit.

## Suggested lab layout
- Control node: RHEL 9.6
- Managed nodes: Ubuntu and RHEL 10
- Connection: SSH with a dedicated non-root account and sudo/become

## Classes
1. Ansible introduction and architecture
2. Installation and configuration
3. Inventory and SSH connectivity
4. Ad-hoc commands
5. Modules and common administration tasks
6. YAML and playbook fundamentals
7. Packages, files, services and firewall
8. Variables, facts and handlers
9. Conditions, loops and registered results
10. Tags, delegation, imports and error handling
11. Jinja2 templates and configuration deployment
12. Roles, Ansible Vault, collections and capstone

## Quick start
1. Review each `classes/Class-XX/README.md`.
2. Copy example inventories from `inventory/` and replace placeholders with lab-only values.
3. Test connectivity before running playbooks.
4. Run playbooks first with `--syntax-check` and `--check`.
5. Commit only reviewed, non-sensitive files.
