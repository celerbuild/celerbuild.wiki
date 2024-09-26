> Assuming you have subscribed to the Standard plan.

CelerBuild offers a streamlined process for setting up and managing your deployment environment. Follow these steps to get started:

## 1. Base Module Configuration
Begin by configuring the fundamental components of your deployment environment. This includes setting up server clusters, individual servers, and environments (Envs).

[Learn more about Base Module Configuration](#1-base-module-configuration-1)

## 2. Project Configuration
Next, set up your project with both basic and deployment-specific settings. This step involves configuring your project's details, Git repository, deployment paths, and build commands.

[Explore Project Configuration](#2-project-configuration-1)

## 3. Initiate Deployment
Once your project is configured, you can start the deployment process. This involves creating a deployment ticket and selecting the branch or tag to deploy.

[Understand how to Initiate Deployment](#3-initiate-deployment-1)

## 4. Execute Deployment Task
Finally, execute the deployment task. This step walks you through starting the deployment process and monitoring its progress.

[Learn about Executing Deployment Tasks](#4-execute-deployment-task-1)

By following these steps, you'll have a fully configured and operational deployment environment with CelerBuild. Each link provides detailed instructions and visual guides to help you through the process.

# 1. Base Module Configuration
Before configuring the project, complete the configuration of Server Clusters, Servers, and Envs under the Base module.

## 1.1 Configure Server Clusters

See the screenshot below for how to add.

![image](https://github.com/user-attachments/assets/271a010f-b24e-4c45-aa0f-225326dda8dd)

## 1.2 Configure Servers
Add servers, including filling in the Server Name, Server IP, SSH Port, and selecting the newly added cluster.

![image](https://github.com/user-attachments/assets/e90987a1-bb40-45b4-b393-7ac84c42cc8b)

## 1.3 Configure Envs

The Envs configuration is built-in by default, you can choose not to configure it or modify it according to your situation.

![image](https://github.com/user-attachments/assets/e4933f9f-b10c-4a32-a0a7-b906f677464f)

# 2. Project Configuration
Project configuration is divided into basic settings and deployment settings.

## 2.1 Basic Project Settings

Fill in the basic project settings according to your situation.

* Project Name: Fill in the corresponding project name. 
* Environment: Select the environment to deploy. In this example, it is a development environment, so select dev.
* Space Selection: After the standard version, you can select default. The Pro version allows adding more.
* Git Repository: Fill in the corresponding git project address.
* Target Deployment Path: Target deployment address.
* Target Deployment Repository Path: Where project packages are stored before deployment.
* Target Repository Version Retention: Limit number of project packages stored before deployment.
* Select Branch/Tag: Choosing whether to use branch or tag deployment.
* Server Cluster: Select the corresponding Server Cluster for deployment.

![image](https://github.com/user-attachments/assets/a50f187d-5d7d-493f-9af9-e117e5fa7ee8)

## 2.2 Project Deployment Settings

* Deployment User: The user who deploys the server, ensuring that this user exists on each server in the service cluster and has permission to execute commands.
* Build Commands: Assuming that the build command for your project is `make build`, and the built package is in the build directory, you need to compress it and store it in the local deployment repository pending subsequent deployment. Here are the specific commands:
```
make build && cd build && tar -zcvf ${LOCAL_PACKAGE_FILE} *
```

In the above example, `make build && cd build` you need to adjust according to your own project situation, but this command `tar -zcvf ${LOCAL_PACKAGE_FILE} *`  must be used, because the system will automatically help you to complete the compression and stored in the local deployment repository waiting for the subsequent deployment.  

* Pre-deployment Commands: This is an optional field, you can leave it blank or fill it in according to your situation.
* Post-deployment Commands: This is an optional field, you can leave it blank or fill it in according to your situation.

![image](https://github.com/user-attachments/assets/aca2ea1c-63c2-450c-8632-92811ea170a8)

# 3. Initiate Deployment
Click `Deployment/Applications`, click Apply for Deployment, initiate a ticket, fill in the title and description, click the sync icon next to Branch to sync the branch or tag, select the branch or tag to deploy, and click `submit` to submit.
![image](https://github.com/user-attachments/assets/5296f4e9-68d5-468e-825b-c3e5ed9a825b)

![image](https://github.com/user-attachments/assets/4cd0bc71-afb6-4f08-b59e-e766df309b2f)


![image](https://github.com/user-attachments/assets/bcda51bb-9bd7-4ae6-b186-a35fa4ef5acd)

![image](https://github.com/user-attachments/assets/34ec7d41-d062-4e29-909c-5f74f393d167)

![image](https://github.com/user-attachments/assets/2dc45988-1076-45a9-b15f-45619d7d911e)


You can view the submitted ticket information in Tickets. For the standard version, the system will automatically approve it without review. For the Pro version, you can enable review to facilitate internal team review.

# 4. Execute Deployment Task

After the Deployment/Applications request is completed, there will be a corresponding ticket task in Tasks, which is NotExecuted by default. Click `Deployment` to start the deployment, and in the deployment interface, click `start` to begin the deployment.

![image](https://github.com/user-attachments/assets/1cf880c0-c906-42c5-8c9e-9c228260e117)

![image](https://github.com/user-attachments/assets/3e8c59d6-abe4-4077-b51b-a9bdde434051)
