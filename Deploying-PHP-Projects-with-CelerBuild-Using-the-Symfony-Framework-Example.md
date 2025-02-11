# Deploying PHP Projects with Symfony Framework

This guide demonstrates how to deploy a PHP project using CelerBuild Standard Version, including:
- Branch deployment for development environment
- Tag deployment for production environment
- Tag version rollback operations

We'll use the [celerbuild-example-php](https://github.com/celerbuild/celerbuild-example-php) project built with the Symfony framework.

> **Note**:
> - This tutorial uses the Standard Version with the admin user
> - For Pro Version features with multiple roles and approval process, please refer to the [Pro Version Guide](/deployment-examples/php-projects/symfony-framework-pro)

## Prerequisites

### 1. System Prerequisites
Complete all [Prerequisites](/prerequisites) setup steps

### 2. PHP Environment Setup

#### Installing PHP and PHP-FPM

##### macOS
```bash
# Using Homebrew
brew install php

# Verify installation
php -v
```

##### Ubuntu/Debian
```bash
# Update package list
sudo apt update

# Install PHP and PHP-FPM
sudo apt install php php-fpm

# Verify installation
php -v
```

##### CentOS/RHEL
```bash
# Install EPEL repository
sudo yum install epel-release

# Install PHP and PHP-FPM
sudo yum install php php-fpm

# Verify installation
php -v
```

> **Note**:
> - PHP and PHP-FPM should be installed on both the CelerBuild machine and the deployment machine.

### 3. Composer Setup

#### Installing Composer

##### macOS, Ubuntu/Debian, CentOS/RHEL
```bash
# Download the installer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

# Install Composer globally
php composer-setup.php --install-dir=/usr/local/bin --filename=composer

# Remove the installer
php -r "unlink('composer-setup.php');"

# Verify installation
composer -v
```

> **Note**:
> - Composer should be installed on the CelerBuild machine for managing PHP dependencies.

### 4. Web Server Setup

#### Installing Nginx

##### Ubuntu/Debian
```bash
# Update package list
sudo apt update

# Install Nginx
sudo apt install nginx

# Start Nginx
sudo systemctl start nginx

# Enable Nginx to start on boot
sudo systemctl enable nginx

# Verify installation
nginx -v
```

##### CentOS/RHEL
```bash
# Install Nginx
sudo yum install nginx

# Start Nginx
sudo systemctl start nginx

# Enable Nginx to start on boot
sudo systemctl enable nginx

# Verify installation
nginx -v
```

> **Note**:
> - Nginx should be installed on the deployment machine, typically a Linux server, to serve the PHP Symfony application.
> - Ensure Nginx is configured to work with PHP-FPM for handling PHP requests.

## Branch Deployment

### 1. Create Server Infrastructure

#### Create Server Cluster
- Navigate to `Global/Server Clusters`
- Create a cluster named "example-php-server-cluster(dev)"

![php-example-create-server-cluster](https://github.com/user-attachments/assets/18dd4536-3a9e-4324-b297-9b1ef717178f)

#### Add Server
- Navigate to the `Global/Servers` section or go to the `Actions` menu of the newly created `example-php-server-cluster(dev)` and select "Servers"
- Select cluster "example-php-server-cluster(dev)"
- Fill in:
  - Server Name
  - Server IP
  - SSH Port

![example-php-add-server](https://github.com/user-attachments/assets/6f394b2c-4582-46c2-bde0-1258822a123b)

### 2. Import Project Template

#### Download Template
- Download project template: celerbuild-example-php-dev.yaml
- Template source: [celerbuild-example-php dev template](https://github.com/celerbuild/celerbuild-example-php/blob/main/project-template/celerbuild-example-php-dev.yaml)

![celerbuild-php-project-template](https://github.com/user-attachments/assets/28b3f646-5cd5-46c4-b950-e2156fe32a80)

#### Import Template
- Navigate to `Projects/Projects`
- Click "Import YAML"
- Upload the downloaded template

![php-example-project-import-yaml](https://github.com/user-attachments/assets/80fe0a0f-0b07-4bcb-9e03-fbf7bc09136a)

#### Create Project
- Review and confirm project settings
- Click "Create Project" to finish

![celerbuild-example-php-dev-import-1](https://github.com/user-attachments/assets/40990f07-3fe7-4bd9-b513-959e50b025ce)

![celerbuild-example-php-dev-import-2](https://github.com/user-attachments/assets/afa09bf1-2dfa-4e65-9817-c5018f38dda5)

### 3. Initiating Deployment
1. Go to `Operations/Applications`
2. Select project "celerbuild-example-php-dev"
3. Fill in Title and Description
4. Click sync icon next to "Branch" and select latest dev branch
5. Click "Submit Application"

![php-apply-deploy-part-1](https://github.com/user-attachments/assets/eec73c70-0eea-4795-9658-c46c0426d71c)

![php-apply-deploy-part-2](https://github.com/user-attachments/assets/a28bfc45-a3e0-4a86-bdaf-d701d796411e)

For detailed steps, see [Creating Deployment](/user-guide/creating-deployment)

### 4. Executing Deployment
1. In `Operations/Tasks`, find your project task
2. Click "Deploy" button
3. On the task page, click "Start Deploy"
4. Monitor Server Status and Operation Logs
5. If issues occur, check error messages and retry deployment after fixing

![php-example-task-1](https://github.com/user-attachments/assets/2d399f97-c088-4a1c-99c0-bd4bdd191236)

![php-example-task-2](https://github.com/user-attachments/assets/f45b4961-93a6-473c-803e-4367e24a4c11)

![php-example-task-3](https://github.com/user-attachments/assets/3bd1c8f2-34ff-4c9c-a622-3c9dc6dbabc8)


### 5. Verification
Access `http://server:8081/version` (replace "server" with your server address)

```bash
# Example command
➜  ~ curl http://server:8081/version

# Expected response
{"version":"1.0.3"}
```

> **Note**:
> - Replace "server" with your actual server IP address
> - A response similar to `{"version":"1.0.3"}` indicates successful deployment
> - If you cannot access the endpoint, check:
>   - Server firewall settings
>   - Port 8081 accessibility
>   - Application running status


## Tag Deployment


### 1. Create Server Infrastructure

#### Create Server Cluster
- Navigate to `Global/Server Clusters`
- Create a cluster named "example-php-server-cluster(prod)"

![php-example-tag-new-server-cluster](https://github.com/user-attachments/assets/6c474b00-3239-4bd3-93e5-f11a80380dde)

#### Add Server
- Navigate to the `Global/Servers` section or go to the `Actions` menu of the newly created `example-php-server-cluster(prod)` and select "Servers"

- Select cluster "example-php-server-cluster(prod)"
- Fill in:
  - Server Name
  - Server IP
  - SSH Port

![php-tag-add-server](https://github.com/user-attachments/assets/04947f2a-75b8-4621-ac4a-20d05ee95881)

### 2. Import Project Template

#### Download Template
- Download project template: celerbuild-example-php-prod.yaml
- Template source: [celerbuild-example-php prod template](https://github.com/celerbuild/celerbuild-example-php/blob/main/project-template/celerbuild-example-php-prod.yaml)

#### Import Template
- Navigate to `Projects/Projects`
- Click "Import YAML"
- Upload the downloaded template


#### Create Project
- Review and confirm project settings
- Click "Create Project" to finish
