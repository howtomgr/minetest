# minetest Installation Guide

minetest is a free and open-source open source voxel game. Minetest provides a free, open-source alternative to Minecraft

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 1GB minimum
  - Storage: 5GB for worlds
  - Network: Game protocol
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 30000 (default minetest port)
  - None
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install minetest
sudo dnf install -y minetest

# Enable and start service
sudo systemctl enable --now minetest

# Configure firewall
sudo firewall-cmd --permanent --add-port=30000/tcp
sudo firewall-cmd --reload

# Verify installation
minetest --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install minetest
sudo apt install -y minetest

# Enable and start service
sudo systemctl enable --now minetest

# Configure firewall
sudo ufw allow 30000

# Verify installation
minetest --version
```

### Arch Linux

```bash
# Install minetest
sudo pacman -S minetest

# Enable and start service
sudo systemctl enable --now minetest

# Verify installation
minetest --version
```

### Alpine Linux

```bash
# Install minetest
apk add --no-cache minetest

# Enable and start service
rc-update add minetest default
rc-service minetest start

# Verify installation
minetest --version
```

### openSUSE/SLES

```bash
# Install minetest
sudo zypper install -y minetest

# Enable and start service
sudo systemctl enable --now minetest

# Configure firewall
sudo firewall-cmd --permanent --add-port=30000/tcp
sudo firewall-cmd --reload

# Verify installation
minetest --version
```

### macOS

```bash
# Using Homebrew
brew install minetest

# Start service
brew services start minetest

# Verify installation
minetest --version
```

### FreeBSD

```bash
# Using pkg
pkg install minetest

# Enable in rc.conf
echo 'minetest_enable="YES"' >> /etc/rc.conf

# Start service
service minetest start

# Verify installation
minetest --version
```

### Windows

```bash
# Using Chocolatey
choco install minetest

# Or using Scoop
scoop install minetest

# Verify installation
minetest --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/minetest

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
minetest --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable minetest

# Start service
sudo systemctl start minetest

# Stop service
sudo systemctl stop minetest

# Restart service
sudo systemctl restart minetest

# Check status
sudo systemctl status minetest

# View logs
sudo journalctl -u minetest -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add minetest default

# Start service
rc-service minetest start

# Stop service
rc-service minetest stop

# Restart service
rc-service minetest restart

# Check status
rc-service minetest status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'minetest_enable="YES"' >> /etc/rc.conf

# Start service
service minetest start

# Stop service
service minetest stop

# Restart service
service minetest restart

# Check status
service minetest status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start minetest
brew services stop minetest
brew services restart minetest

# Check status
brew services list | grep minetest
```

### Windows Service Manager

```powershell
# Start service
net start minetest

# Stop service
net stop minetest

# Using PowerShell
Start-Service minetest
Stop-Service minetest
Restart-Service minetest

# Check status
Get-Service minetest
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream minetest_backend {
    server 127.0.0.1:30000;
}

server {
    listen 80;
    server_name minetest.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name minetest.example.com;

    ssl_certificate /etc/ssl/certs/minetest.example.com.crt;
    ssl_certificate_key /etc/ssl/private/minetest.example.com.key;

    location / {
        proxy_pass http://minetest_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName minetest.example.com
    Redirect permanent / https://minetest.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName minetest.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/minetest.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/minetest.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:30000/
    ProxyPassReverse / http://127.0.0.1:30000/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend minetest_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/minetest.pem
    redirect scheme https if !{ ssl_fc }
    default_backend minetest_backend

backend minetest_backend
    balance roundrobin
    server minetest1 127.0.0.1:30000 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R minetest:minetest /etc/minetest
sudo chmod 750 /etc/minetest

# Configure firewall
sudo firewall-cmd --permanent --add-port=30000/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status minetest

# View logs
sudo journalctl -u minetest -f

# Monitor resource usage
top -p $(pgrep minetest)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/minetest"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/minetest-backup-$DATE.tar.gz" /etc/minetest /var/lib/minetest

echo "Backup completed: $BACKUP_DIR/minetest-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop minetest

# Restore from backup
tar -xzf /backup/minetest/minetest-backup-*.tar.gz -C /

# Start service
sudo systemctl start minetest
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u minetest -n 100
sudo tail -f /var/log/minetest/minetest.log

# Check configuration
minetest --version

# Check permissions
ls -la /etc/minetest
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 30000

# Test connectivity
telnet localhost 30000

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep minetest)

# Check disk I/O
iotop -p $(pgrep minetest)

# Check connections
ss -an | grep 30000
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  minetest:
    image: minetest:latest
    ports:
      - "30000:30000"
    volumes:
      - ./config:/etc/minetest
      - ./data:/var/lib/minetest
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update minetest

# Debian/Ubuntu
sudo apt update && sudo apt upgrade minetest

# Arch Linux
sudo pacman -Syu minetest

# Alpine Linux
apk update && apk upgrade minetest

# openSUSE
sudo zypper update minetest

# FreeBSD
pkg update && pkg upgrade minetest

# Always backup before updates
tar -czf /backup/minetest-pre-update-$(date +%Y%m%d).tar.gz /etc/minetest

# Restart after updates
sudo systemctl restart minetest
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/minetest

# Clean old logs
find /var/log/minetest -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/minetest
```

## Additional Resources

- Official Documentation: https://docs.minetest.org/
- GitHub Repository: https://github.com/minetest/minetest
- Community Forum: https://forum.minetest.org/
- Best Practices Guide: https://docs.minetest.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
