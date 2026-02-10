# Ansible playbooks

## Debian

### Prerequisites

```bash
sudo apt install ansible git
```

### server (inventory workflow)

```bash
git clone https://github.com/alexeydonov/playbooks.git
cd playbooks
```

Create an inventory for the target host (replace `server.example.com` and user as needed):

```bash
cat > inventory.ini <<'EOF'
[server]
server.example.com ansible_user=debian
EOF
```

```bash
ansible-playbook -i inventory.ini debian/server.yml --become
```

### desktop (inventory workflow)

```bash
git clone https://github.com/alexeydonov/playbooks.git
cd playbooks
```

Create an inventory for the target host:

```bash
cat > inventory.ini <<'EOF'
[desktop]
desktop.example.com ansible_user=debian
EOF
```

```bash
ansible-playbook -i inventory.ini debian/desktop.yml --become
```

### user (inventory workflow)

```bash
git clone https://github.com/alexeydonov/playbooks.git
cd playbooks
```

Create an inventory for the target host:

```bash
cat > inventory.ini <<'EOF'
[user]
workstation.example.com ansible_user=debian
EOF
```

```bash
ansible-playbook -i inventory.ini debian/user.yml
```

For prompt colors use:

```bash
ansible-playbook -i inventory.ini debian/user.yml -e prompt=PRESET
```

Available presets:

- `green` (default)
- `red`
- `pink`
- `magenta`
- `orange`
- `yellow`

## macOS

### Prerequisites

```zsh
sudo port install ansible git
```

### Ports (inventory workflow)

```zsh
git clone https://github.com/alexeydonov/playbooks.git
cd playbooks
```

Create an inventory for the target host:

```zsh
cat > inventory.ini <<'EOF'
[ports]
mac.example.com ansible_user=admin
EOF
```

```zsh
ansible-playbook -i inventory.ini macos/ports.yml --become
```

### user (inventory workflow)

```zsh
git clone https://github.com/alexeydonov/playbooks.git
cd playbooks
```

Create an inventory for the target host:

```zsh
cat > inventory.ini <<'EOF'
[user]
mac.example.com ansible_user=admin
EOF
```

```zsh
ansible-playbook -i inventory.ini macos/user.yml
```
