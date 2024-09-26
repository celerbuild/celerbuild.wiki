> Assuming you have subscribed to the Pro plan.

The Pro version is mainly for team use. It adds Users, Spaces, and Members on top of the standard version.

- Users: Only admins have permission to operate. Mainly for managing all users, including adding, editing, deleting users, etc.
- Spaces: Only admins have permission to operate. Multiple spaces can be created to assign users as owners. Mainly used for project classification management. 

- Members: Members can be added and edited for already created projects. Project members can be assigned roles: Owner, Master, Developer, and Reporter.
  - Owner: Has full project management permissions, including viewing, editing, project review, and project member management.
  - Master: Can review projects, mainly sharing the review permissions of the Owner.
  - Developer: Can apply for deployment and rollback.
  - Reporter: Can only view tickets and deployment tasks.

# 1. Admin Role

Assuming your team has 3 people: one leader (you) and two developers.

After installing CelerBuild, the admin completes adding users, adding spaces, adding Server Clusters, and adding Servers.

## 1.1 Add Users
By default, you log in as the admin user. The leader can act as the admin and first create two developers under Users.
![image](https://github.com/user-attachments/assets/3511225d-a121-4e4b-bcfe-c99c8ab019aa)

## 1.2 Add Space

Regarding Spaces, there is a default space named `default`. You can choose to add more. For the created spaces, you can set the owner. The space owner can create projects within that space.

![image](https://github.com/user-attachments/assets/4d44358f-c863-4e6b-8f06-06db8a61975b)

## 1.3 Add Server Cluster

Create a cluster of servers in preparation for adding servers later.

![image](https://github.com/user-attachments/assets/c9c933dd-761e-4a3f-9bb4-b663edad3823)

## 1.4 Add Server

Adding one or more servers involves filling in the server name, server IP, SSH port, and selecting the server cluster that has been created.
![image](https://github.com/user-attachments/assets/22a3cc9b-b25e-4255-8d06-7090e122e2d8)

# 2. Space Owner Role

## 2.1 Create Project
Admins or space owners can create projects. For usage see `Project Configuration` in the `Usage (Personal)` section.

## 2.2 Add Project Members
Admins or space owners can add project members for the project.
![image](https://github.com/user-attachments/assets/d0428fde-85e5-4667-8fbe-26fc11c1b97e)

## 2.3 Set Project Master
The project owner can designate a developer as the master to share review permissions. This developer will then have review rights and can appear in the reviewer list when developers apply for deployment.

![image](https://github.com/user-attachments/assets/5b0eca9a-dac8-433b-a139-b20be847c0da)

# 3. Project Owner Role
Have full project management access, including viewing, editing, project deployment review and project member management.

![image](https://github.com/user-attachments/assets/c5db308c-3355-4479-b662-87ffac145919)

![image](https://github.com/user-attachments/assets/1e7604b7-41a1-4c75-945d-00c59e7e3758)

![image](https://github.com/user-attachments/assets/570e7bf0-deae-4aaf-8b92-8b456338409f)

# 4. Project Master Role

Own the project deployment review. when the applicant applies for project deployment, it will appear in the list of assigned project reviewers.

![image](https://github.com/user-attachments/assets/ca28e4ad-e0ac-4aa4-bc74-82a867845770)

When you receive a review deployment request from a developer, you can go to notifications

![image](https://github.com/user-attachments/assets/250a2cc2-5f31-4261-8b67-2521b81647ee)

# 5. Developer Role

Developers can log in and initiate a deployment request under `Deployment/Requests`, selecting who to review (the owner of the project or the master of the project).

Once approved, the applicant can publish the task under `Tasks`. For information on initiating and executing deployment tasks, see the `Usage (Personal)` section.

# 6. Reporter Role
Reporters can view only tickets and deployment tasks, as well as projects for deployment tasks.

![image](https://github.com/user-attachments/assets/e68a41b2-6c36-4899-a2de-acbadea38241)

![image](https://github.com/user-attachments/assets/5e9f6c74-708b-4b62-af1e-3c12d10c2d78)


