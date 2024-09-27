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
Before setting up your project in CelerBuild, it's essential to configure the Base module components: Server Clusters, Servers, and Environments (Envs). This guide will walk you through the process step-by-step.

## 1.1 Configure Server Clusters

Server clusters help organize your servers into logical groups, making management easier.

To add a new server cluster:

* Navigate to the Base Module section
* Click on "Server Clusters"
* Select "Add New Cluster"
* Enter a name for your cluster
* Click "Submit" to create the cluster

![image](https://github.com/user-attachments/assets/271a010f-b24e-4c45-aa0f-225326dda8dd)

## 1.2 Configure Servers

Once you've set up your server clusters, you can add individual servers to them.

To add a new server:

* Go to the "Servers" section in the Base Module
* Click "Add New Server"
* Fill in the following details:
    * Server Name
    * Server IP
    * SSH Port
* Select the cluster you want to add this server to
* Click "Add Server" to save

![image](https://github.com/user-attachments/assets/e90987a1-bb40-45b4-b393-7ac84c42cc8b)

## 1.3 Configure Envs

Environments in CelerBuild allow you to manage different deployment stages (e.g., development, staging, production).

> Note: CelerBuild comes with pre-configured environments by default. You can use these as-is or modify them to suit your needs.

To modify environments:

* Navigate to the "Envs" section in the Base Module
* Click on an existing environment to edit, or "Add New Environment"
* Customize the settings as needed
* Save your changes


![image](https://github.com/user-attachments/assets/e4933f9f-b10c-4a32-a0a7-b906f677464f)

# 2. Project Configuration
CelerBuild project configuration consists of two main sections: Basic Settings and Deployment Settings. This guide will walk you through each section to help you set up your project effectively.

## 2.1 Basic Project Settings

Configure the fundamental aspects of your project:

* **Project Name**: Enter a unique, descriptive name.

* **Environment**: Select the deployment environment (e.g., dev, staging, production).

* **Space Selection**:
   * Standard version: Use 'default'
   * Pro version: Add and select multiple spaces
* **Git Repository**: Provide the URL of your project's Git repository.

* **Target Deployment Path**: Specify the server path for project deployment.

* **Target Deployment Repository Path**: Define the storage location for project packages pre-deployment.

* **Target Repository Version Retention**: Set the number of project package versions to retain.

* **Branch/Tag Selection**:

   * Branch: Specify which branches to use
   * Tag: Set the number of latest tags to use
> * Note: Limiting the number of branches or tags improves synchronization efficiency during deployment requests.

* **Server Cluster**: Choose the deployment server cluster.

![image](https://github.com/user-attachments/assets/a50f187d-5d7d-493f-9af9-e117e5fa7ee8)

## 2.2 Project Deployment Settings

After basic configuration, set up deployment specifics:

* **Deployment User**: Specify the user account for deployment execution. Ensure this user:

   * Exists on all cluster servers
   * Has necessary execution permissions
* **Build Commands**: Enter project build commands. Example:

```
make build && cd build && tar -zcvf ${LOCAL_PACKAGE_FILE} *
```

This command performs the following actions:

* make build: Executes the build process defined in your Makefile.
* cd build: Changes the current directory to the 'build' folder.
* tar -zcvf ${LOCAL_PACKAGE_FILE} *: Creates a compressed tar archive of all files in the current directory.

> Important Notes:
> 
> * Adjust make build && cd build to match your project's specific build process.
> * The tar -zcvf ${LOCAL_PACKAGE_FILE} * command is a required fixed syntax. It must be included at the end of your build command to package > local files for deployment.
> * ${LOCAL_PACKAGE_FILE} is a built-in variable that CelerBuild uses to identify the package for deployment.
> * This packaging step is crucial for preparing your files for the subsequent deployment and extraction process.


When defining your build commands, ensure that you include your project-specific build steps followed by the required tar command. This ensures that your project is correctly built and packaged for deployment.

**Pre-deployment Commands** (Optional): Commands to run before the main deployment process. Refer to the following example using built-in variables.

**Post-deployment Commands** (Optional): Commands to run after the main deployment process. An example is executing the start script:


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
