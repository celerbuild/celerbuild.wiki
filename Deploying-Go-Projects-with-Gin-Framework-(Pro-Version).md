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
- Leader (Tom): Admin + Space Owner + Project Owner
- Username: tom
- Email: tom@example.com

- Developer A (Jerry): Project Master
- Username: jerry
- Email: jerry@example.com

- Developer B (Bob): Developer
- Username: bob
- Email: bob@example.com

### 2. Initial Setup Process (by Tom)

#### 2.1 Create Users
1. Navigate to `Base/Users`
2. Create team members' accounts:
```
Create Jerry's account:
- Username: jerry
- Email: jerry@example.com

Create Bob's account:
- Username: bob
- Email: bob@example.com
   ```

> **Note**:
> - By default, there is an admin user
> - You can promote yourself (Tom) to admin and then delete the default admin user

![create-user-1](https://github.com/user-attachments/assets/9216f24f-ff3b-4be2-a9e6-b29a23d4a0d8)
![create-user-2](https://github.com/user-attachments/assets/d885eea8-968d-464f-a088-191afb6cfa5c)



#### 2.2 Create Space
1. Navigate to `Global/Spaces`
2. Create new space:
    - Name: go-example-space


![create-space](https://github.com/user-attachments/assets/35731a5e-aeba-4789-883e-59370314eb2d)

#### 2.3 Import Space Members

Import members from the global user pool to ensure team members have access and can collaborate.

![import-members](https://github.com/user-attachments/assets/3b75e4f8-4e8d-4206-9789-25e0dab272af)

![space-members](https://github.com/user-attachments/assets/a51e846c-0f44-4555-b1ba-70fb43e905fa)

#### 2.4 Set Space Owner

Designate a member as the space owner, responsible for managing resources and permissions within the space.
In this example, set Tom as the Space Owner.

![set-space-owner](https://github.com/user-attachments/assets/bd9ce6dc-6672-42a0-b390-796423e8c0ab)


### 3. Create Server Infrastructure

#### 3.1 Create Server Clusters
1. Navigate to `Global/Server Clusters`
2. Create development cluster:
    - Click "New"
    - Fill in cluster details:
        - Name: pro-example-go-server-cluster(dev)
        - Select Environment: dev
        - Select Status: Available
    - Click "Create"

![create-server-cluster](https://github.com/user-attachments/assets/3ade25f2-0020-440e-8166-a42b0806f6f2)


3. Create production cluster:
    - Click "New"
    - Fill in cluster details:
        - Name: pro-example-go-server-cluster(prod)
        - Select Environment: prod
        - Select Status: Available
    - Click "Create"

![create-server-cluster-prod](https://github.com/user-attachments/assets/63bb894e-290a-47fc-8a8d-d345ea39fac4)


#### 3.2 Add Servers
1. Navigate to `Global/Servers`
2. Add development server:
- Click "New"
- Fill in server details:
 - Select cluster: pro-example-go-server-cluster(dev)
 - Server Name: pro-go-dev-server-1
 - Server IP: Your server IP
 - SSH Port: Your SSH port (default: 22)



- Click "Create"

![create-server](https://github.com/user-attachments/assets/2fd5b7b0-2f64-40b3-a1a2-618d31288eed)



3. Add production server:
- Click "New"
- Fill in server details:
 - Select cluster: pro-example-go-server-cluster(prod)
 - Server Name: pro-go-prod-server-1
 - Server IP: Your server IP
 - SSH Port: Your SSH port (default: 22)


- Click "Create"

![create-prod-server](https://github.com/user-attachments/assets/184f6a68-4d52-40d2-9847-735c164228ac)


> **Note**:
> - Server names are prefixed with "pro-" to distinguish from standard version
> - Ensure SSH access is properly configured for each server
> - Multiple servers can be added to each cluster if needed

#### 3.3 Import Space Server Clusters

1. Locate the left navigation and select `Space Resources`, then choose `Server Cluster`.
2. Switch to the space you created earlier, `go-example-space`.
3. Click the "Import Server Clusters" button and select the existing server cluster from Global to import.

Once imported, the space server cluster can be used as a selectable server cluster list for projects within the current space.

![space-server-cluster](https://github.com/user-attachments/assets/1dda749d-d76a-48f0-b132-362982c400fa)
![space-resources](https://github.com/user-attachments/assets/7000f78e-f047-4dab-a9bd-f98c78f5f2d6)


### 4. Create Projects

#### 4.1 Development Project

##### Download Template
- Download project template: celerbuild-example-go-dev.yaml
- Template source: [celerbuild-example-go dev template](https://github.com/celerbuild/celerbuild-example-go/blob/main/project-template/celerbuild-example-go-dev.yaml)

![Download Dev Template](https://github.com/user-attachments/assets/13ce1c95-816b-4a85-a96f-865c8aa2e6dc)

##### Import Template
The imported project name, Space, and server cluster need to be changed, and others need to be modified according to your own requirements

1. Navigate to `Projects/Projects`
2. Click "Import YAML"
3. Upload the downloaded template
4. Configure development project:
 - Project name: "pro-celerbuild-example-go-dev"
 - Disable deployment approval requirement (It is off by default)
5. Click "Create"

![image](https://github.com/user-attachments/assets/ee07dd24-d6c5-4c51-b423-d47966587905)
![image](https://github.com/user-attachments/assets/5a08714b-53a9-4d15-8b5f-b53bd27a17be)

Add team members:
  - Jerry (Project Master)
  - Bob (Developer)

![image](https://github.com/user-attachments/assets/518390cf-4ec4-46e9-ac6c-c8c9f91bcada)
![image](https://github.com/user-attachments/assets/41cdbef5-2da7-4f64-8e04-951c2eb64c02)
![image](https://github.com/user-attachments/assets/27337cf3-1994-4b4c-86b7-97ce7c1f7484)

#### 4.2 Production Project

##### Download Template
- Download project template: celerbuild-example-go-prod.yaml
- Template source: [celerbuild-example-go prod template](https://github.com/celerbuild/celerbuild-example-go/blob/main/project-template/celerbuild-example-go-prod.yaml)

![Download Prod Template](https://github.com/user-attachments/assets/d20831b9-152f-453a-b425-c7e847c33239)

##### Import Template
1. Navigate to `Projects/Projects`
2. Click "Import YAML"
3. Upload the downloaded template
4. Configure production project:
- Project name: "pro-celerbuild-example-go-prod"

5. Click "Create"

![Import Prod Project](https://github.com/user-attachments/assets/a5065941-6d42-496e-b9cc-150ece1c3eca)
![image](https://github.com/user-attachments/assets/f0be7a63-76e6-4606-aedb-a6a357528a61)

Enable deployment approval requirement

![image](https://github.com/user-attachments/assets/b7cb4612-e335-4465-8e9e-3020172f6682)

Add team members:
 - Jerry (Project Master)
 - Bob (Developer)

Set Jerry as Project Master

![image](https://github.com/user-attachments/assets/f1da5db5-3f39-45df-b106-9ed858992b19)
![image](https://github.com/user-attachments/assets/d13c4afc-e1cf-4aa1-b7f0-f3881ac3fa3d)
![image](https://github.com/user-attachments/assets/5ef68630-3316-4519-b193-5b1c316e5c6a)

> **Note**:
> - Development project allows direct deployment without approval
> - Production project requires approval from Project Owner (Tom) or Project Master (Jerry)
> - Project templates can be found in the [example repository](https://github.com/celerbuild/celerbuild-example-go/tree/main/project-template)
> - Make sure to review project settings before creation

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
1. Developer B (Bob) creates deployment for dev environment:
```
Navigate to `Operations/Applications`
- Select project "pro-celerbuild-example-go-dev"
- Fill in:
  Title: "Deploy version update to Dev"
  Description: "Updating version constant in routes.go:
  - Changed Version constant from 1.0.5 to 1.0.6
  - Testing version endpoint update
  Branch: dev"
- Select dev branch
- Click "Submit Application"
```
![Create Dev Deployment](https://github.com/user-attachments/assets/105a6385-6bdd-4dd1-9517-31a79c6aa9af)
![image](https://github.com/user-attachments/assets/d84ac3f3-b0ae-4e79-ad41-6d9885d3772b)

2. Developer B (Bob) executes deployment:
```
Navigate to `Operations/Tasks`
- Find the deployment task
- Click "Deploy"
- Click "Start Deploy"
- Monitor deployment progress in Operation Logs
```
![Execute Dev Deployment](https://github.com/user-attachments/assets/d5caf8e6-307e-49cf-b918-fe382abbef1e)
![image](https://github.com/user-attachments/assets/155868ea-ca41-43e4-b880-e5f00878b7d4)

3. Verify deployment:
```bash
# Check version endpoint
curl http://server:8080/version
{"version":"1.0.6"}

# Check main endpoint
curl http://server:8080/
{"message":"Hello World from CelerBuild!"}
```

### Scenario 2: Production Tag Deployment
1. Developer B (Bob) creates deployment for prod environment:
```
Navigate to `Operations/Applications`
- Select project "pro-celerbuild-example-go-prod"
- Fill in:
  Title: "Deploy v1.0.6 to Production"
  Description: "Updating production version to 1.0.6:
  - Version constant updated in routes.go
  - All endpoints tested in development
  - No breaking changes"
- Select tag "v1.0.6"
- Submit for review
```

> **Note**:
> - Here we select v1.0.6 as an example
> - For testing rollback operations, you can:
>   1. First deploy v1.0.5 (refer to [Rollback Operations](#rollback-operations))
>   2. Then deploy v1.0.6
>   3. Finally perform rollback to v1.0.5
> - The deployment process remains the same regardless of which tag version you select


![image](https://github.com/user-attachments/assets/a8fb0b59-2caa-4c6d-a8df-089555402d35)
![image](https://github.com/user-attachments/assets/74bf0b30-7fb0-48d0-ad3f-3aaa4b259062)


2. Developer A (Jerry) reviews and approves:
```
Navigate to `Operations/Applications`
- Find pending deployment
- Review deployment details
- Add approval comments:
  "Version update verified in development environment.
   Basic endpoints tested successfully.
   Approved for production deployment."
- Click "Approve"
```
![image](https://github.com/user-attachments/assets/d6814974-e15c-4ad8-9f33-e75f5fd60f27)
![image](https://github.com/user-attachments/assets/51ee7861-d472-4d9b-a17d-5ec120ca5839)



3. Developer B (Bob) executes deployment:
```
Navigate to `Operations/Tasks`
- Find approved deployment
- Click "Deploy"
- Click "Start Deploy"
- Monitor deployment progress
```
![image](https://github.com/user-attachments/assets/c5d746ed-33b8-4f76-8ed2-539d4fe96321)

![image](https://github.com/user-attachments/assets/41049bad-b73d-4014-bd1c-a271f5f723ce)

![image](https://github.com/user-attachments/assets/1de32128-4c8d-499c-9db1-3d9a629dc033)

4. Verify deployment:
```bash
# Check version endpoint
curl http://server:8080/version
{"version":"1.0.6"}

# Check main endpoint
curl http://server:8080/
{"message":"Hello World from CelerBuild!"}
```

## Rollback Operations

> **Note**:
> - Branch deployment rollback is not demonstrated here because the system only maintains the latest committed version
> - We'll demonstrate rollback using tag deployments instead
> - Rollback can only be performed to previously deployed tags in the system

### Tag Deployment Rollback Example

#### 1. Initial Deployment (v1.0.5)
> For detailed deployment steps, refer to the [Production Tag Deployment](/deployment-examples/go-projects/gin-framework-pro#scenario-2-production-tag-deployment) section above.

1. Developer B (Bob) creates deployment:
```
Navigate to `Operations/Applications`
- Select project "pro-celerbuild-example-go-prod"
- Fill in:
  Title: "Initial Deploy v1.0.5"
  Description: "Initial production deployment:
  - Version: v1.0.5
  - Base version for testing rollback
  - All endpoints tested in development"
- Select tag "v1.0.5"
- Submit for review
```

2. Developer A (Jerry) reviews and approves
3. Developer B (Bob) executes deployment
4. Verify deployment:
```bash
curl http://server:8080/version
{"version":"1.0.5"}
```

#### 2. Upgrade to v1.0.6
> For detailed deployment steps, refer to the [Production Tag Deployment](/deployment-examples/go-projects/gin-framework-pro#scenario-2-production-tag-deployment) section above.


1. Developer B (Bob) creates deployment:
```
Navigate to `Operations/Applications`
- Select project "pro-celerbuild-example-go-prod"
- Fill in:
  Title: "Upgrade to v1.0.6"
  Description: "Production version upgrade:
  - From: v1.0.5
  - To: v1.0.6
  - All endpoints verified in development"
- Select tag "v1.0.6"
- Submit for review
```

2. Developer A (Jerry) reviews and approves
3. Developer B (Bob) executes deployment
4. Verify upgrade:
```bash
curl http://server:8080/version
{"version":"1.0.6"}
```

#### 3. Rollback to v1.0.5
1. Developer B (Bob) initiates rollback:
```
Navigate to `Operations/Applications`
- Find project
- Click Actions → "Apply Rollback"
- Fill in:
  Title: "Rollback from v1.0.6 to v1.0.5"
  Description: "Rolling back production version:
  - Current version: v1.0.6
  - Target version: v1.0.5
  - Reason: Version compatibility issues
  - Impact: Minor API inconsistencies
  - Urgency: High"
- Select rollback version v1.0.5
- Submit for review
```
![image](https://github.com/user-attachments/assets/44eaa869-6c85-4df9-b96c-d3997cc99277)
![image](https://github.com/user-attachments/assets/b24bd43a-472d-47d7-975d-c31521dbb899)



2. Leader (Tom) reviews and approves:
```
Navigate to `Operations/Applications`
- Review rollback request
- Add approval comments:
  "Reviewed version compatibility issues.
   Confirmed API inconsistencies in v1.0.6.
   Rollback to v1.0.5 approved."
- Click "Approve"
```

![image](https://github.com/user-attachments/assets/1d570ae7-29d1-41d6-85b6-affe1bd98ccb)
![image](https://github.com/user-attachments/assets/3da4b6fb-b0bc-4d80-b132-f6366864fe2c)

> **Note**:
> - Both Project Owner (Tom) and Project Master (Jerry) have permission to review rollback requests
> - In this example, we demonstrate Tom reviewing the rollback for clarity of role responsibilities
> - In practice, Jerry could also review and approve this rollback request

3. Developer B (Bob) executes rollback:
```
Navigate to `Operations/Tasks`
- Find rollback task
- Click "Rollback"
- Click "Start Rollback"
- Monitor rollback progress
```

![image](https://github.com/user-attachments/assets/1d8323b2-7afe-472f-be7b-6217346296c4)
![image](https://github.com/user-attachments/assets/a4fc808e-f6d7-4f32-be8a-6a1dbd8fea10)
![image](https://github.com/user-attachments/assets/32ccc436-06f8-45db-aed9-ed4900c330fa)

4. Verify rollback:
```bash
curl http://server:8080/version
{"version":"1.0.5"}
```

For detailed rollback instructions, see:
- [Rollback Deployment](/user-guide/rollback-deployment#initiating-a-rollback)
- [Execute Deployment Task](/user-guide/execute-deployment-task)