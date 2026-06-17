# Ansible — Otomatisasi Infrastructure

> Dokumentasi lengkap tentang Ansible: konsep, komponen, cara kerja, dan best practices.

## Daftar Isi

- [Apa itu Ansible?](#apa-itu-ansible)
- [Kenapa Pakai Ansible?](#kenapa-pakai-ansible)
- [Arsitektur Ansible](#arsitektur-ansible)
- [Konsep Inti](#konsep-inti)
  - [Control Node](#control-node)
  - [Managed Nodes](#managed-nodes)
  - [Inventory](#inventory)
  - [Modules](#modules)
  - [Tasks](#tasks)
  - [Playbooks](#playbooks)
  - [Roles](#roles)
  - [Variables](#variables)
  - [Facts](#facts)
  - [Handlers](#handlers)
  - [Templates](#templates)
- [Instalasi](#instalasi)
- [Struktur Project](#struktur-project)
- [Contoh Playbook](#contoh-playbook)
- [Ansible Vault](#ansible-vault)
- [Ansible Galaxy](#ansible-galaxy)
- [Tips & Best Practices](#tips--best-practices)
- [Perbandingan dengan Tool Lain](#perbandingan-dengan-tool-lain)
- [Referensi](#referensi)

---

## Apa itu Ansible?

Ansible adalah **open-source automation tool** yang dikembangkan oleh **Red Hat** (sebelumnya oleh Michael DeHann). Ansible dipakai untuk:

- **Configuration Management** — pastikan semua server punya konfigurasi yang konsisten
- **Application Deployment** — deploy app ke banyak server sekaligus
- **Orchestration** — koordinasikan multi-step deployment across multiple systems
- **Provisioning** — setup server dari nol (install package, buat user, konfigurasi network)

### Karakteristik Utama

| Aspek | Keterangan |
|---|---|
| **Agentless** | Gak perlu install agent di target server — cukup SSH |
| **Idempotent** | Jalankan playbook 100x, hasilnya sama dengan jalan 1x |
| **Declarative** | Lu definisin **state** yang diinginkan, bukan step-by-step |
| **YAML-based** | Semua config ditulis dalam YAML — mudah dibaca manusia |
| **Extensible** | Bisa bikin custom modules dalam bahasa apapun |

---

## Kenapa Pakai Ansible?

### vs Manual Setup
```
Manual:   SSH ke server 1 → install nginx → edit config → restart
          SSH ke server 2 → install nginx → edit config → restart
          SSH ke server 3 → install nginx → edit config → repeat...

Ansible:  ansible-playbook setup-nginx.yml
          → Semua server ke-setup otomatis
```

### Keuntungan

1. **Cepat** — setup ratusan server dalam menit
2. **Konsisten** — gak ada "works on my machine" syndrome
3. **Auditable** — semua config ada di file YAML (version control ready)
4. **Repeatable** — bisa dijalankan kapan aja, hasilnya sama
5. **Simple** — YAML syntax, gak perlu bahasa pemrograman khusus
6. **Agentless** — cukup SSH + Python di target

---

## Arsitektur Ansible

```
┌─────────────────────────────────────────────────┐
│                  CONTROL NODE                    │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │Inventory │  │Playbooks │  │  Roles/Vars   │  │
│  └────┬─────┘  └────┬─────┘  └──────┬────────┘  │
│       │              │               │           │
│       └──────────────┼───────────────┘           │
│                      │                           │
│              ┌───────▼───────┐                   │
│              │  Ansible      │                   │
│              │  Engine       │                   │
│              └───────┬───────┘                   │
└──────────────────────┼──────────────────────────┘
                       │ SSH (port 22)
          ┌────────────┼────────────┐
          │            │            │
    ┌─────▼────┐ ┌─────▼────┐ ┌─────▼────┐
    │ Node 1   │ │ Node 2   │ │ Node 3   │
    │ (web)    │ │ (db)     │ │ (cache)  │
    └──────────┘ └──────────┘ └──────────┘
```

---

## Konsep Inti

### Control Node

Mesin tempat Ansible diinstall dan dijalankan. Dari sini lu jalanin semua perintah `ansible` dan `ansible-playbook`.

**Requirements:**
- Linux / macOS / WSL
- Python 3.9+
- Ansible terinstall

### Managed Nodes

Server/target yang akan dikelola oleh Ansible. **Gak perlu install Ansible** di sini — cukup:

- SSH access dari control node
- Python 3 terinstall (untuk most modules)

### Inventory

Daftar server yang akan dikelola. Bisa berupa file **INI** atau **YAML**.

**Contoh (INI):**
```ini
[webservers]
web1.example.com
web2.example.com

[dbservers]
db1.example.com

[all:children]
webservers
dbservers

[webservers:vars]
ansible_user=deploy
ansible_python_interpreter=/usr/bin/python3
```

**Contoh (YAML):**
```yaml
all:
  children:
    webservers:
      hosts:
        web1.example.com:
        web2.example.com:
      vars:
        ansible_user: deploy
    dbservers:
      hosts:
        db1.example.com:
```

### Modules

**Building blocks** dari Ansible. Setiap task memanggil sebuah module.

| Module | Fungsi |
|---|---|
| `apt` / `yum` / `dnf` | Package management |
| `copy` | Copy file dari control node ke target |
| `template` | Copy file dengan variable substitution |
| `service` | Manage systemd services |
| `file` | Manage file/directory permissions |
| `user` | Manage user accounts |
| `command` / `shell` | Jalankan command |
| `git` | Clone/pull repository |
| `ufw` | Firewall rules |

> Ada **3000+ built-in modules**. Lihat lengkapnya di [docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/index_module.html).

### Tasks

Satu unit kerja dalam Ansible. Setiap task memanggil satu module.

```yaml
- name: Install nginx
  apt:
    name: nginx
    state: present
    update_cache: yes
```

### Playbooks

File YAML yang berisi **list of plays**. Setiap play mendefinisikan task yang jalan di sekelompok hosts.

```yaml
---
- name: Setup web servers
  hosts: webservers
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

### Roles

Cara mengorganisir playbook yang kompleks. Role memisahkan concern ke folder terpishtah.

```
roles/
  nginx/
    tasks/
      main.yml
    handlers/
      main.yml
    templates/
      nginx.conf.j2
    files/
    vars/
      main.yml
    defaults/
      main.yml
    meta/
      main.yml
```

### Variables

Ansible mendefinisikan variables di berbagai level dengan **precedence** (priority):

```
Lowest precedence  →  defaults di role
                    →  group_vars/
                    →  host_vars/
                    →  inventory vars
                    →  play vars
                    →  task vars
                    →  extra vars (-e)
Highest precedence ←  extra vars
```

### Facts

Informasi otomatis tentang managed node yang dikumpulkan Ansible:

```yaml
- name: Show OS info
  debug:
    msg: "{{ ansible_distribution }} {{ ansible_distribution_version }}"
```

Facts yang tersedia: OS, IP, hostname, CPU, memory, disk, network interfaces, dll.

### Handlers

Task yang **hanya jalan kalau di-trigger** oleh `notify`. Biasanya buat restart service setelah config berubah.

```yaml
- name: Copy nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Restart nginx

handlers:
  - name: Restart nginx
    service:
      name: nginx
      state: restarted
```

### Templates

Menggunakan **Jinja2** template engine untuk generate file config yang dinamis:

```nginx
# templates/nginx.conf.j2
server {
    listen {{ nginx_port | default(80) }};
    server_name {{ server_name }};
    root {{ document_root }};
}
```

---

## Instalasi

### Via pip (Recommended)

```bash
# Buat virtualenv
python3 -m venv ~/ansible-env
source ~/ansible-env/bin/activate

# Install ansible
pip install ansible

# Verify
ansible --version
```

### Via Package Manager

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install ansible

# Fedora/RHEL
sudo dnf install ansible

# macOS
brew install ansible
```

### Install Collection Tambahan

```bash
# Install collection dari Galaxy
ansible-galaxy collection install community.general
ansible-galaxy collection install ansible.posix
```

---

## Struktur Project

Struktur standar untuk project Ansible:

```
my-ansible-project/
├── ansible.cfg                 # Konfigurasi Ansible
├── inventory/
│   ├── production/             # Inventory untuk production
│   │   ├── hosts.yml
│   │   ├── group_vars/
│   │   │   ├── all.yml
│   │   │   └── webservers.yml
│   │   └── host_vars/
│   │       └── web1.yml
│   └── staging/                # Inventory untuk staging
│       ├── hosts.yml
│       └── group_vars/
│           └── all.yml
├── playbooks/
│   ├── site.yml                # Main playbook
│   ├── webserver.yml
│   └── database.yml
├── roles/
│   ├── common/
│   ├── nginx/
│   └── postgresql/
├── files/
├── templates/
├── vars/
│   └── secrets.yml             # Encrypt pakai ansible-vault
├── requirements.yml            # List roles/collections dari Galaxy
└── run.sh                      # Wrapper script
```

### ansible.cfg

```ini
[defaults]
inventory = inventory/production/hosts.yml
roles_path = roles
remote_user = deploy
host_key_checking = False
stdout_callback = yaml

[privilege_escalation]
become = True
become_method = sudo
become_user = root
```

---

## Contoh Playbook

### Setup LEMP Stack

```yaml
---
- name: Setup LEMP Stack
  hosts: webservers
  become: yes
  vars:
    php_version: "8.2"
    mysql_root_password: "{{ vault_mysql_root_password }}"

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install Nginx
      apt:
        name: nginx
        state: present
      notify: Restart Nginx

    - name: Install MySQL
      apt:
        name:
          - mysql-server
          - mysql-client
        state: present

    - name: Install PHP
      apt:
        name:
          - php{{ php_version }}-fpm
          - php{{ php_version }}-mysql
          - php{{ php_version }}-cli
          - php{{ php_version }}-curl
        state: present

    - name: Copy Nginx vhost config
      template:
        src: templates/vhost.conf.j2
        dest: /etc/nginx/sites-available/{{ domain }}
      notify: Reload Nginx

    - name: Enable vhost
      file:
        src: /etc/nginx/sites-available/{{ domain }}
        dest: /etc/nginx/sites-enabled/{{ domain }}
        state: link
      notify: Reload Nginx

    - name: Remove default vhost
      file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Reload Nginx

    - name: Ensure services are running
      service:
        name: "{{ item }}"
        state: started
        enabled: yes
      loop:
        - nginx
        - mysql
        - php{{ php_version }}-fpm

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted

    - name: Reload Nginx
      service:
        name: nginx
        state: reloaded
```

### Jalankan Playbook

```bash
# Dry run (check mode)
ansible-playbook playbooks/site.yml --check

# Jalankan
ansible-playbook playbooks/site.yml

# Jalankan di inventory tertentu
ansible-playbook -i inventory/staging/hosts.yml playbooks/site.yml

# Jalankan specific tag
ansible-playbook playbooks/site.yml --tags "nginx"

# Pass extra variables
ansible-playbook playbooks/site.yml -e "domain=example.com"

# Limit ke specific host
ansible-playbook playbooks/site.yml --limit web1.example.com

# Verbose output
ansible-playbook playbooks/site.yml -vvv
```

---

## Ansible Vault

Ansible Vault buat **encrypt sensitive data** (password, API keys, dll).

```bash
# Buat file terenkripsi
ansible-vault create vars/secrets.yml

# Edit file terenkripsi
ansible-vault edit vars/secrets.yml

# Encrypt file existing
ansible-vault encrypt vars/secrets.yml

# Decrypt file
ansible-vault decrypt vars/secrets.yml

# Lihat isi file terenkripsi
ansible-vault view vars/secrets.yml
```

### Pakai Vault di Playbook

```yaml
# vars/secrets.yml (encrypted)
vault_mysql_root_password: supersecret123

# playbook
- name: Setup database
  hosts: dbservers
  vars_files:
    - vars/secrets.yml
  tasks:
    - name: Set MySQL root password
      mysql_user:
        name: root
        password: "{{ vault_mysql_root_password }}"
```

```bash
# Jalankan dengan vault password
ansible-playbook playbooks/site.yml --ask-vault-pass

# Atau pakai vault password file
ansible-playbook playbooks/site.yml --vault-password-file ~/.vault_pass
```

---

## Ansible Galaxy

**Ansible Galaxy** adalah public repository untuk share roles.

```bash
# Install role dari Galaxy
ansible-galaxy install geerlingguy.nginx

# Install dari requirements file
ansible-galaxy install -r requirements.yml

# Buat role baru
ansible-galaxy init my-role

# Publish role ke Galaxy
ansible-galaxy publish --import
```

### requirements.yml

```yaml
roles:
  - name: geerlingguy.nginx
    version: 3.1.0
  - name: geerlingguy.mysql

collections:
  - name: community.general
  - name: ansible.posix
```

---

## Tips & Best Practices

### 1. Selalu Pakai Check Mode Dulu
```bash
ansible-playbook site.yml --check --diff
```
Lihat perubahan sebelum apply.

### 2. Pakai Roles untuk Reusability
Jangan taruh semua task di satu playbook besar. Pisahin ke roles.

### 3. Encrypt Sensitive Data
Selalu pakai `ansible-vault` untuk password, API keys, dan secrets.

### 4. Pakai Tags
```yaml
- name: Install nginx
  apt:
    name: nginx
    state: present
  tags: [install]
```
```bash
ansible-playbook site.yml --tags "install"
```

### 5. Idempotency
Pastikan task lu **idempotent** — bisa dijalankan berkali-kali tanpa efek samping.

### 6. Pakai `become` Secara Spesifik
Jangan set `become: yes` di level play kalau cuma beberapa task yang butuh root.

### 7. Version Control
Semua playbook, roles, dan inventory harus di-commit ke Git. **Tecuali** vault-encrypted files tanpa password.

### 8. Pakai `ansible-lint`
```bash
pip install ansible-lint
ansible-lint playbooks/site.yml
```

### 9. Struktur Inventory per Environment
```
inventory/
  production/
  staging/
  development/
```

### 10. Dokumentasi di Setiap Role
Setiap role harus punya `meta/main.yml` dan README yang jelas.

---

## Perbandingan dengan Tool Lain

| Aspek | Ansible | Puppet | Chef | Terraform |
|---|---|---|---|---|
| **Type** | Config Mgmt + Orchestration | Config Mgmt | Config Mgmt | Provisioning |
| **Agent** | Agentless (SSH) | Agent required | Agent required | Agentless (API) |
| **Language** | YAML (declarative) | Puppet DSL (declarative) | Ruby (imperative) | HCL (declarative) |
| **Push/Pull** | Push | Pull (agent check-in) | Pull (agent check-in) | Push |
| **Learning Curve** | Low | High | High | Medium |
| **Best For** | Config + Deploy | Large-scale config | Complex config | Infrastructure provisioning |
| **Idempotent** | Yes | Yes | Yes | Yes |

### Kapan Pakai Ansible?
- Setup & konfigurasi server
- Deploy aplikasi
- Orchestration multi-tier
- Ad-hoc task di banyak server

### Kapan Pakai Terraform?
- Provisioning cloud resources (AWS, GCP, Azure)
- Infrastructure as Code untuk cloud

> **Best combo:** Terraform untuk provisioning infrastructure, Ansible untuk konfigurasi setelah provisioning.

---

## Referensi

- **Official Docs:** https://docs.ansible.com
- **Ansible Galaxy:** https://galaxy.ansible.com
- **Best Practices:** https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html
- **Module Index:** https://docs.ansible.com/ansible/latest/collections/index_module.html
- **Linter:** https://ansible-lint.readthedocs.io

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*
