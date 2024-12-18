# Deploying Go Projects with Gin Framework (Pro Version)

This guide demonstrates how to deploy a Go project using CelerBuild Pro Version, covering both branch and tag deployments with multiple roles. We'll use the [celerbuild-example-go](https://github.com/celerbuild/celerbuild-example-go) project built with the Gin framework.

> **Note**
> This tutorial uses the Pro Version. For Standard Version features, please refer to the [Standard Version Guide](/deployment-examples/go-projects/gin-framework).

## Prerequisites

### 1. System Prerequisites
Complete all [Prerequisites](/prerequisites) setup steps

### 2. Go Environment Setup

#### Installing Go

##### macOS
```bash
# Using Homebrew
brew install go

# Verify installation
go version
```

##### Ubuntu/Debian
```bash
# Add the repository
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt update

# Install Go
sudo apt install golang-go

# Verify installation
go version
```

##### CentOS/RHEL
```bash
# Install Go
sudo yum install epel-release
sudo yum install golang

# Verify installation
go version
```

#### Environment Variables
Add these lines to your shell profile (~/.bashrc, ~/.zshrc, etc.):
```bash
# Go environment variables
export GOPATH=$HOME/go
export GOROOT=/usr/local/go  # This might vary based on installation method
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
```

> **Note**:
> - The deployment process uses [makefile](https://github.com/celerbuild/celerbuild-example-go/blob/dev/makefile) for testing and building
> - Minimum Go version required: 1.16 or later
> - After setting environment variables, run `source ~/.bashrc` (or your shell profile) to apply changes

### 3. Build Tools Setup

#### Installing Make Tool

##### macOS
```bash
# make is included in Command Line Tools
xcode-select --install

# Verify installation
make --version
```

##### Ubuntu/Debian
```bash
# make is usually pre-installed, if not:
sudo apt update
sudo apt install make

# Verify installation
make --version
```

##### CentOS/RHEL
```bash
# make is usually pre-installed, if not:
sudo yum install make

# Verify installation
make --version
```

> **Note**:
> - Most Unix-like systems (macOS, Linux) come with `make` pre-installed
> - For macOS, if `make` is not found, installing Command Line Tools will include it
> - The deployment process requires `make` for building and packaging operations

## Role Setup and Permissions

### 1. Team Structure
- Leader: Admin + Space Owner + Project Owner
- Developer A: Project Master
- Developer B: Developer

### 2. Role Setup Process (by Leader)
1. Create Users:
```
Navigate to `Settings/Users`
- Create Developer A account
- Create Developer B account
   ```

2. Create Space:
```
Navigate to `Spaces/Spaces`
- Create new space "go-example-space"
- Set self (Leader) as Space Owner
   ```

3. Create Projects:
```
Navigate to `Projects/Projects`

Development Project:
- Import dev project template YAML
- Set project name: "celerbuild-example-go-dev"
- Add all team members
- No approval required for deployments

Production Project:
- Import prod project template YAML
- Set project name: "celerbuild-example-go-prod"
- Add all team members
- Set Developer A as Project Master
- Enable deployment approval
   ```

## Deployment Workflows

### Development Environment
> Note: Development environment deployments don't require approval

#### Developer Role (Developer A or B)
1. Create deployment application
2. Execute deployment directly
3. Monitor deployment status

### Production Environment

#### 1. Regular Deployment
Developer Role (Developer A or B):
- Create deployment application
- Fill in deployment details
- Submit for review
- Monitor application status

Project Owner/Master Role (Leader/Developer A):
- Review deployment application
- Approve/Reject with comments
- Execute approved deployment
- Monitor deployment process

#### 2. Rollback Deployment
Developer Role (Developer A or B):
- Create rollback application
- Select version to rollback
- Submit for review
- Monitor rollback status

Project Owner/Master Role (Leader/Developer A):
- Review rollback application
- Approve/Reject with comments
- Execute approved rollback
- Monitor rollback process

## Example Deployment Scenarios

### Scenario 1: Development Branch Deployment
1. Developer B creates deployment for dev environment:
```
Navigate to `Operations/Applications`
- Select project "celerbuild-example-go-dev"
- Fill in Title and Description
- Select dev branch
- Click "Submit Application"
   ```

2. Developer B executes deployment:
```
Navigate to `Operations/Tasks`
- Find the deployment task
- Click "Deploy"
- Click "Start Deploy"
- Monitor deployment progress
   ```

3. Verify deployment:
```bash
curl http://server:8080/version
{"version":"1.0.6"}
   ```

### Scenario 2: Production Tag Deployment
1. Developer B creates deployment for prod environment:
```
Navigate to `Operations/Applications`
- Select project "celerbuild-example-go-prod"
- Fill in:
  Title: "Deploy v1.0.6"
  Description: "Production deployment of v1.0.6"
- Select tag "v1.0.6"
- Submit for review
   ```

2. Developer A (Project Master) reviews and approves:
```
Navigate to `Operations/Applications`
- Find pending deployment
- Review deployment details
- Add approval comments
- Click "Approve"
   ```

3. Developer A executes deployment:
```
Navigate to `Operations/Tasks`
- Find approved deployment
- Click "Deploy"
- Click "Start Deploy"
- Monitor deployment progress
   ```

4. Verify deployment:
```bash
curl http://server:8080/version
{"version":"1.0.6"}
   ```

### Scenario 3: Production Rollback
1. Developer B initiates rollback:
```
Navigate to `Operations/Applications`
- Find project
- Click Actions → "Apply Rollback"
- Fill in:
  Title: "Rollback to v1.0.5"
  Description: "Rolling back from v1.0.6 to v1.0.5"
- Select rollback version v1.0.5
- Submit for review
   ```

2. Leader (Project Owner) reviews and approves:
```
Navigate to `Operations/Applications`
- Review rollback request
- Add approval comments
- Click "Approve"
   ```

3. Leader executes rollback:
```
Navigate to `Operations/Tasks`
- Find rollback task
- Click "Rollback"
- Click "Start Rollback"
- Monitor rollback progress
   ```

4. Verify rollback:
```bash
curl http://server:8080/version
{"version":"1.0.5"}
   ```

For detailed instructions, see:
- [Creating Deployment](/user-guide/creating-deployment)
- [Execute Deployment Task](/user-guide/execute-deployment-task)
- [Rollback Deployment](/user-guide/rollback-deployment)