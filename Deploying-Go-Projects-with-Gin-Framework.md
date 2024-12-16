# Deploying Go Projects with Gin Framework

This guide demonstrates how to deploy a Go project using CelerBuild, covering both branch and tag deployments. We'll use the `celerbuild-example-go` project built with the Gin framework.

> **Note**
> This tutorial uses the Standard Version with the admin user. For Pro Version features, please refer to the [Pro Version Guide](/pro-version-guide).

## Prerequisites

1. Complete all [Prerequisites](/prerequisites) setup steps

## Branch Deployment Setup

### 1. Create Server Infrastructure

#### Create Server Cluster
- Navigate to `Base/Server Clusters`
- Create a cluster named "example-go-server-cluster(dev)"

![Create Server Cluster](https://github.com/user-attachments/assets/8f0b204b-24fe-45d7-9335-b2323ba3fa5a)

#### Add Server
- Go to `Base/Servers` and click "New"
- Fill in:
- Server Name
- Server IP
- SSH Port
- Select cluster "example-go-server-cluster(dev)"

![Add Server](https://github.com/user-attachments/assets/0e90185c-332e-479d-b0db-61958ac51083)

### 2. Import Project Template

#### Download Template
- Download project template: celerbuild-example-go-dev.yaml
- Template source: [celerbuild-example-go dev template](https://github.com/celerbuild/celerbuild-example-go/blob/main/project-template/celerbuild-example-go-dev.yaml)

![Download Template](https://github.com/user-attachments/assets/13e0441f-7017-44dd-82d1-95d39f0c9dee)

#### Import Template
- Navigate to `Projects/Projects`
- Click "Import YAML"
- Upload the downloaded template

![Import Template](https://github.com/user-attachments/assets/13669288-9f5c-49b0-aeeb-84a6621aed90)

#### Create Project
- Review and confirm project settings
- Click "Create" to finish

![Create Project](https://github.com/user-attachments/assets/b1295862-531b-4d7b-915d-c21d33fe42ff)

### 3. Initiating Deployment
1. Go to `Operations/Applications`
2. Select project "celerbuild-example-go-dev"
3. Fill in Title and Description
4. Click sync icon next to "Branch" and select latest dev branch
5. Click "Submit Application"

![image](https://github.com/user-attachments/assets/ee4df16f-2247-4492-a2a0-21b1e699e7d4)

![image](https://github.com/user-attachments/assets/036b8fc6-000f-44e8-8562-769ff4fe5321)

For detailed steps, see [Creating Deployment](/user-guide/creating-deployment)

### 4. Executing Deployment
1. In `Operations/Tasks`, find your project task
2. Click "Deploy" button
3. On the task page, click "Start Deploy"
4. Monitor Server Status and Operation Logs
5. If issues occur, check error messages and retry deployment after fixing

![image](https://github.com/user-attachments/assets/78a4d04b-366b-4724-b0a9-d8d7d7269b9f)
 
![image](https://github.com/user-attachments/assets/9326130e-3356-48d8-8b70-140830aab383)

For detailed steps, see [Execute Deployment Task](/user-guide/execute-deployment-task)

### 5. Verification
Access `http://server:8080/version` (replace "server" with your server address)

```
➜  ~ curl http://3.23.17.200:8080/version
{"version":"1.0.6"}%
```
> **Note**: Ensure port 8080 is accessible on your server

## Tag Deployment Setup

### 1. Create Server Infrastructure

#### Create Server Cluster
- Navigate to `Base/Server Clusters`
- Create a cluster named "example-go-server-cluster(prod)"

![Create Production Cluster](https://github.com/user-attachments/assets/37dd99ac-b1da-46c8-84c3-5468709e1285)

#### Add Server
- Go to `Base/Servers` and click "New"
- Fill in:
- Server Name
- Server IP
- SSH Port
- Select cluster "example-go-server-cluster(prod)"

![Add Production Server](https://github.com/user-attachments/assets/b0ab916a-121a-4ae3-b7d5-f88088643b2f)

### 2. Import Project Template

#### Download Template
- Download project template: celerbuild-example-go-prod.yaml
- Template source: [celerbuild-example-go prod template](https://github.com/celerbuild/celerbuild-example-go/blob/main/project-template/celerbuild-example-go-prod.yaml)

![Download Production Template](https://github.com/user-attachments/assets/bb52940a-495e-41ac-af6d-67ea4d941cd7)

#### Import Template
- Navigate to `Projects/Projects`
- Click "Import YAML"
- Upload the downloaded template

![Import Production Template](https://github.com/user-attachments/assets/a5065941-6d42-496e-b9cc-150ece1c3eca)

#### Create Project
- Review and confirm project settings
- Click "Create" to finish

![Create Production Project](https://github.com/user-attachments/assets/220419d1-6e4c-4384-8e9a-b22650b7d142)

### 3. Initiating Deployment
1. Go to `Operations/Applications`
2. Select project "celerbuild-example-go-prod"
3. Fill in Title and Description
4. Click sync icon next to "Tag" and select latest tag
5. Click "Submit Application"


For detailed steps, see [Creating Deployment](/user-guide/creating-deployment)

### 4. Executing Deployment
Follow the same steps as branch deployment execution.

## Rollback Operations

### Branch Rollback
1. In `Operations/Applications`, find your project
2. Click Actions (three dots) and select "Apply Rollback"
3. Fill in Title and Description
4. Click sync icon next to "Select Rollback Branch" and choose dev branch
5. Click "Submit Application"

### Tag Rollback
1. Follow same steps as branch rollback
2. Instead of branch, select tag version when prompted

### Executing Rollback
1. Go to `Operations/Tasks`
2. Find your rollback task
3. Click "Rollback" in Actions
4. Click "Start Rollback" on the task page
5. Monitor Server Status and Operation Logs
6. Fix any issues and retry if needed

For detailed rollback instructions, see:
- [Rollback Deployment](/user-guide/rollback-deployment#initiating-a-rollback)
- [Execute Deployment Task](/user-guide/execute-deployment-task)