# Ansible Docker & Jenkins Installation

This Ansible playbook automates the installation and configuration of Docker and Jenkins on Ubuntu and CentOS systems. The playbook uses role-based architecture for better organization and maintainability.


## 🚀 Features

- **Multi-OS Support**: Compatible with Ubuntu and CentOS distributions
- **Docker Installation**: Installs Docker CE with all required components
- **Jenkins Setup**: Installs Jenkins with Java dependencies
- **Service Management**: Automatically starts and enables services
- **Role-Based Architecture**: Modular and reusable code structure

## 📋 Prerequisites

- **Ansible**: Version 2.9 or higher
- **Target System**: Ubuntu 18.04+ or CentOS 7+
- **Privileges**: sudo/root access on target hosts
- **Network**: Internet connectivity for package downloads

## 🛠️ Installed Components

### Docker Components
- Docker Community Edition (docker-ce)
- Docker CLI (docker-ce-cli)
- Containerd runtime (containerd.io)
- Docker Buildx plugin
- Docker Compose plugin

### Jenkins Components
- OpenJDK 21 (Java Runtime Environment)
- Jenkins LTS version
- Required system fonts (fontconfig)

## 📖 Usage

### Basic Execution

Run the playbook on localhost:

```bash
ansible-playbook play.yml
```

### Custom Inventory

Run against specific hosts:

```bash
ansible-playbook -i inventory.yml play.yml
```

### Check Mode (Dry Run)

Test the playbook without making changes:

```bash
ansible-playbook play.yml --check
```

### Verbose Output

Run with detailed output:

```bash
ansible-playbook play.yml -v
```

## 📊 What the Playbook Does

### Docker Role
1. Updates package repositories
2. Installs required certificates and curl
3. Adds Docker's official GPG key and repository
4. Installs Docker and related packages
5. Starts and enables Docker service
6. Verifies installation with hello-world container

### Jenkins Role
1. Downloads and adds Jenkins repository key
2. Configures Jenkins package repository
3. Installs Java runtime dependencies
4. Installs Jenkins package
5. Starts and enables Jenkins service

## 🔍 Post-Installation

### Docker Verification

Check Docker status:
```bash
sudo systemctl status docker
docker --version
```

### Jenkins Access

1. **Service Status**: `sudo systemctl status jenkins`
2. **Web Interface**: Access Jenkins at `http://your-server:8080`
3. **Initial Password**: Located at `/var/lib/jenkins/secrets/initialAdminPassword`

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```


## 📝 Example Commands

### Complete Installation Process

```bash
# Clone or download the playbook
git clone <repository-url>
cd ansible-docker-jenkins

# Run the installation
ansible-playbook play.yml

# Verify installations
docker --version
java --version
sudo systemctl status jenkins
```

### Post-Installation Setup

```bash
# Get Jenkins initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# Add current user to docker group (logout required)
sudo usermod -aG docker $USER

# Test Docker installation
docker run hello-world
```