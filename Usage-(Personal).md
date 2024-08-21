> Assuming you have subscribed to the Standard or Pro version.

After installing CelerBuild, the built-in admin user is: admin. The default password is: adminadmin (please change the password after logging in).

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

![image](https://github.com/user-attachments/assets/a608ecbf-73d6-46ac-ba13-d4b65054abd6)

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
![image](https://github.com/user-attachments/assets/f7a17c9b-6611-4b98-8ac7-ed47304c06c8)
![image](https://github.com/user-attachments/assets/470a0887-6d04-49a1-9a0a-801cd075c7fe)

You can view the submitted ticket information in Tickets. For the standard version, the system will automatically approve it without review. For the Pro version, you can enable review to facilitate internal team review.

# 4. Execute Deployment Task

After the Deployment/Applications request is completed, there will be a corresponding ticket task in Tasks, which is NotExecuted by default. Click `Deployment` to start the deployment, and in the deployment interface, click `start` to begin the deployment.

![image](https://github.com/user-attachments/assets/117d5e75-4039-4244-8562-7e21686bd328)

![image](https://github.com/user-attachments/assets/231f01b9-214d-400f-ba51-1f9c1e30737b)
