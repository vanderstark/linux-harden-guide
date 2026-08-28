# Linux Server Hardening Guide

## Tujuan
Membuat server Linux tetap aman dari serangan hacker dengan langkah-langkah prosedural yang dapat diotomatisasi.

## Daftar Isi
1. [Persiapan](#persiapan)
2. [SSH Key-Based Authentication](#ssh-key-based-authentication)
3. [Firewall (UFW)](#firewall-ufw)
4. [Fail2ban](#fail2ban)
5. [Nonaktifkan Service yang Tidak Perlu](#nonaktifkan-service-yang-tidak-perlu)
6. [Update Otomatis](#update-otomatis)
7. [Security Headers](#security-headers)
8. [Verifikasi & Checklist](#verifikasi--checklist)

---

## Persiapan
```bash
# Update dulu
sudo apt update && sudo apt upgrade -y
```

---

## SSH Key-Based Authentication

### Generate SSH Key (jika belum punya)
```bash
ssh-keygen -t ed25519 -C "hermes@bos.id"
```

### Salin Key ke Server
```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server-ip
```

### Konfigurasi SSH (`/etc/ssh/sshd_config`)
```bash
sudo nano /etc/ssh/sshd_config

# Pastikan ada baris berikut:
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
Port 62222                    # ganti port standar 22
AllowUsers hermes             # ganti user sesuai kebutuhan
MaxAuthTries 3
ClientAliveInterval 300
```

### Restart SSH
```bash
sudo systemctl restart sshd
```

---

## Firewall (UFW)

### Aktifkan UFW
```bash
sudo apt install ufw -y
```

### Atur Kebijakan Dasar
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

### Izinkan Port yang Diperlukan
```bash
sudo ufw allow 62222/tcp      # SSH (ganti port)
sudo ufw allow http           # port 80
sudo ufw allow https          # port 443
```

### Aktifkan UFW
```bash
sudo ufw enable --force
sudo ufw status verbose
```

---

## Fail2ban

### Instalasi
```bash
sudo apt install fail2ban -y
```

### Konfigurasi Dasar (`/etc/fail2ban/jail.local`)
```bash
sudo mkdir -p /etc/fail2ban/jail.d
cat <<'EOF' | sudo tee /etc/fail2ban/jail.local
[sshd]
enabled = true
port = 62222
logpath = %(syslog_log)s
maxretry = 3
bantime = 3600
findtime = 600
EOF

sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

---

## Nonaktifkan Service yang Tidak Perlu

### Daftar Service Aktif
```bash
sudo systemctl list-unit-files --type=service | grep enabled
```

### Contoh Service yang Dapat Dimatikan
```bash
sudo systemctl stop vsftpd
sudo systemctl disable vsftpd
sudo systemctl stop telnet
sudo systemctl disable telnet
sudo systemctl stop rpcbind
sudo systemctl disable rpcbind
```

---

## Update Otomatis

### Instalasi Unattended-Upgrades
```bash
sudo apt install unattended-upgrades -y
```

### Aktifkan Otomatis
```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

---

## Security Headers

### AppArmor
```bash
sudo apt install apparmor -y
sudo aa-status
```

### SSHGuard (opsional tambahan)
```bash
sudo apt install sshguard -y
```

---

## Verifikasi & Checklist

### Cek Port Terbuka
```bash
sudo ss -tuln
```

### Cek Proses Jangka
```bash
sudo netstat -tulnp | grep -v '127.0.0.1'
```

### Cek AppArmor
```bash
sudo aa-status
```

### Cek Fail2ban
```bash
sudo fail2ban-client status
```

---

## Checklist Keamanan Cepat

| Langkah | Status |
|---------|--------|
| SSH Key-only | ✅ |
| Port SSH ganti | ✅ |
| UFW aktif | ✅ |
| Fail2ban | ✅ |
| Service non-perlu dimatikan | ✅ |
| Update otomatis | ✅ |

---

## Script Hardening Otomatis

```bash
#!/bin/bash
# harden-linux.sh - Harden Linux Server (Run as root)

# Update
apt update && apt upgrade -y

# SSH Hardening
sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sed -i 's/^#MaxAuthTries.*/MaxAuthTries 3/' /etc/ssh/sshd_config
sed -i 's/^#Port.*/Port 62222/' /etc/ssh/sshd_config
systemctl restart sshd

# UFW
ufw default deny incoming
ufw default allow outgoing
ufw allow 62222/tcp
ufw allow http
ufw allow https
ufw enable --force

# Fail2ban
apt install fail2ban -y
cat <<'EOF' > /etc/fail2ban/jail.local
[sshd]
enabled = true
port = 62222
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
EOF
systemctl enable --now fail2ban

# Unattended-upgrades
apt install unattended-upgrades -y
dpkg-reconfigure -plow unattended-upgrades

echo "HARDENING SELESAI!"
```

---

## Referensi
- [CIS Benchmark Ubuntu Linux](https://www.cisecurity.org/benchmark/ubuntu_linux)
- [Ubuntu Security Guide](https://ubuntu.com/server/docs/security)