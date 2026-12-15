# Class 07 — Packages, Files, Services and Firewall

## Learning objectives
- Install packages across Red Hat and Debian families.
- Manage service state.
- Deploy files and directories.
- Understand firewall differences and safe change control.

## Theory
Use `ansible.builtin.package` for package operations where a package name is common. When names differ by distribution, use facts or variables. For example, Apache HTTP Server is commonly `httpd` on RHEL and `apache2` on Ubuntu.

Use `ansible.builtin.service` to start, stop, enable or disable services. Firewall management is distribution- and tool-dependent. RHEL commonly uses firewalld; Ubuntu may use UFW or nftables depending on configuration. Do not assume the same firewall module or service is available everywhere.

## Practical playbook
Save as `playbooks/webserver.yml`:
```yaml
---
- name: Install and start Apache web server
  hosts: linux
  become: true
  vars:
    apache_package:
      RedHat: httpd
      Debian: apache2
    apache_service:
      RedHat: httpd
      Debian: apache2
  tasks:
    - name: Install Apache package
      ansible.builtin.package:
        name: "{{ apache_package[ansible_os_family] }}"
        state: present

    - name: Ensure Apache is enabled and started
      ansible.builtin.service:
        name: "{{ apache_service[ansible_os_family] }}"
        state: started
        enabled: true

    - name: Deploy a simple web page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: "<h1>Managed by Ansible</h1>\\n"
        mode: "0644"
```

Run only against disposable lab VMs after confirming repositories and web-server policy:
```bash
ansible-playbook -i inventory/lab.ini playbooks/webserver.yml --syntax-check
ansible-playbook -i inventory/lab.ini playbooks/webserver.yml --check
ansible-playbook -i inventory/lab.ini playbooks/webserver.yml
```

## Firewall exercise
First inspect the platform and firewall tool manually. Then write a separate platform-specific playbook to permit HTTP only in the isolated lab. Confirm the intended zone/interface before changing firewall rules.

## Knowledge check
1. Why can package names differ by OS family?
2. What is the difference between `state: started` and `enabled: true`?
3. Why should firewall changes be tested carefully?

## Troubleshooting
- Package install fails: check repository configuration and package name.
- Service not found: verify installed package and service name.
- Web page not reachable: inspect service, listening port, routing and firewall.
