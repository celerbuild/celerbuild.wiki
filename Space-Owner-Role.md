# Space Owner Role in CelerBuild

As a Space Owner in CelerBuild, you have key responsibilities in managing projects and team members within your designated space. This guide will walk you through your main tasks and how to perform them effectively.

## Key Responsibilities

1. Creating projects (manually or via YAML import)
2. Managing project members and roles
3. Maintaining project access control

## Creating Projects in Your Space

You can create projects in two ways: manually or by importing a YAML configuration.

### Method 1: Manual Creation

1. Navigate to `Projects/Projects` in the main menu

2. Click on "New" button

3. Fill in the project details:
    - Project Name
    - Environment (dev/staging/prod)
    - Space (automatically shows spaces you have access to)
    - Other project configurations

4. Configure deployment settings:
    - Git repository
    - Deployment path
    - Build commands
    - Other deployment configurations

![image](https://github.com/user-attachments/assets/22daadad-2377-47f3-9bb7-abc21eb35cb3)

### Method 2: Import YAML

For quick project setup, you can import a YAML configuration:

1. Navigate to `Projects/Projects` in the main menu
2. Click "Import YAML" button
3. Select your YAML file
4. Review and confirm the configuration

 
![image](https://github.com/user-attachments/assets/2223bf0e-d21f-40e8-9720-f85dc3b88464)


## Notes About Space Access

The Space selection during project creation is based on your access permissions:
- Only spaces where you have access will be displayed
- If you belong to a single space, it will be pre-selected
- Space permissions are managed by space owners

## Additional Resources

For comprehensive project setup instructions, see our [Project Configuration Guide](/for-individuals/project-configuration) which covers:
- Basic project settings
- Repository configuration
- Deployment settings
- Build and deployment commands

## Managing Project Members and Roles

When a project is created, the Space Owner automatically becomes the Project Owner. As a Project Owner, you can manage member roles within your projects.

### Adding Project Members

You can add and manage members for each project in your space.

![Project Members Management](https://github.com/user-attachments/assets/72eda76e-2667-4bf0-ad43-3b8723fd54b2)

1. Navigate to the Projects section
2. Click on "Members"
3. To add a new member:
- Click "New"
- Search for the user by name or email
- Select their role (Developer, Reporter, etc.)
- Click "Create" to confirm

![Adding Project Members](https://github.com/user-attachments/assets/d41c15b6-914d-4a2f-b9fd-bce4ac024b71)

### Editing Member Roles

As a Project Owner, you can adjust member roles according to project needs. Here's an example of promoting a developer to Master role:

1. Navigate to the Members section
2. Click on "Edit" next to the member's name
3. Select the new role (e.g., "Master")
4. Confirm the change

![Editing Member Roles](https://github.com/user-attachments/assets/f00069a4-1ace-43a1-a7e4-209dafde9c4f)

> **Note**: The Master role has special permissions, including the ability to review deployment requests. Ensure members have the necessary experience before granting this role.

## Maintaining Project Access Control

As a Space Owner, you are responsible for:
- Regularly reviewing and updating member roles
- Ensuring appropriate access levels for team members
- Managing role-based permissions effectively
- Monitoring project access security

## Best Practices

- Regularly review project memberships and roles
- Assign roles based on team members' responsibilities and experience
- Ensure all team members understand their roles and permissions
- Maintain clear communication about role changes within the team
- Foster a collaborative environment while maintaining security