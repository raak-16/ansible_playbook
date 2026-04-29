# Ansible Experiment – README (Single Machine / Localhost)

## Objective

Run Ansible on the same system (no remote machine) and automate Apache installation using roles and playbooks.

---

## Key Change

No SSH, no remote IP.
Everything runs on **localhost**.

---

## 1. Install Ansible

```bash
sudo apt update
sudo apt install -y ansible
ansible --version
```

---

## 2. Create Working Directory

```bash
mkdir -p ~/ansible-setup
cd ~/ansible-setup
```

---

## 3. Create Inventory File

```bash
nano inventory.ini
```

Content:

```ini
[webservers]
localhost ansible_connection=local
```

Meaning:

* Forces Ansible to run locally (no SSH)

---

## 4. Test Connection

```bash
ansible all -i inventory.ini -m ping
```

Expected:

```
localhost | SUCCESS => { "ping": "pong" }
```

---

## 5. Create Role

```bash
ansible-galaxy init my_web_role
```

---

## 6. Define Tasks

```bash
cd my_web_role/tasks
nano main.yml
```

Content:

```yaml
---
- name: Install Apache
  apt:
    name: apache2
    state: present
    update_cache: yes

- name: Ensure Apache is running
  service:
    name: apache2
    state: started
    enabled: yes
```

---

## 7. Create Playbook

```bash
cd ~/ansible-setup
nano site.yml
```

Content:

```yaml
---
- name: Configure web server
  hosts: webservers
  become: true
  roles:
    - my_web_role
```

---

## 8. Run Playbook

```bash
ansible-playbook -i inventory.ini site.yml -K
```

---

## 9. Verify

```bash
sudo systemctl status apache2
apache2 -v
```

---

## Result

Apache is installed and running on the same system using Ansible.

---

## Reality Note

* SSH step is eliminated
* Inventory still required
* `ansible_connection=local` is the only critical change
* Same structure (role + playbook) still applies
