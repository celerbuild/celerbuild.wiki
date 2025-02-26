# Dependencies

## 1. System Requirements

CelerBuild is designed for Linux and macOS environments. While Windows is not directly supported, you can use a virtual machine running Linux.

### Hardware Requirements
- CPU:
  - Minimum: 1 core
  - Recommended: 2+ cores (Required for parallel deployments)
- RAM:
  - Minimum: 1GB
  - Recommended: 2GB+
- Storage:
  - Minimum: 10GB available space (Actual requirements depend on deployment package sizes, logs, and local database if used)

### Virtual Machine Setup for Windows Users
If you're using Windows, you can run CelerBuild by:
1. Installing a virtual machine software (like VirtualBox or VMware)
2. Setting up a Linux distribution (Ubuntu 20.04+, CentOS 7+, or Debian 10+)
3. Allocating at least 2 CPU cores and 4GB RAM to the virtual machine

## 2. Install MariaDB

CelerBuild requires MariaDB. If you don't have MariaDB installed, follow these steps:

### Ubuntu/Debian
```shell copy
sudo apt update
sudo apt install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo mysql_secure_installation
```
When running the mysql_secure_installation command, follow the prompts for security settings.

### CentOS/RHEL
```shell copy
sudo yum update
sudo yum install mariadb-server
sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo mysql_secure_installation
```

### Mac OS
```shell copy
brew update
brew install mariadb
brew services start mariadb
```

## 3. Deploy Public Key

To enable secure, password-less SSH access between CelerBuild and your deployment servers:

1. Generate an SSH key pair (if you haven't already):
```bash copy
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

2. Copy the public key to your clipboard:
```bash copy
# On macOS:
pbcopy < ~/.ssh/id_rsa.pub

# On Linux:
cat ~/.ssh/id_rsa.pub | xclip -selection clipboard  # Requires xclip
# Or simply display it:
cat ~/.ssh/id_rsa.pub
```

3. Add the public key to remote servers:

Option 1: Using ssh-copy-id (Recommended)
```bash copy
ssh-copy-id user@remote_server
```

Option 2: Manual setup
```bash copy
# SSH into your remote server
ssh user@remote_server

# Create .ssh directory and set permissions
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Add your public key to authorized_keys
echo 'your-public-key' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

4. Test the connection:
```bash copy
ssh user@remote_server
```

You should now be able to connect without a password prompt.

Note: For AWS EC2 instances, you might need to use the .pem file initially:
```bash copy
ssh -i /path/to/your/key.pem ec2-user@ec2-xx-xx-xx-xx.compute-1.amazonaws.com
```