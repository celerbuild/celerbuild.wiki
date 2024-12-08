# Space Owner Role in CelerBuild

As a Space Owner in CelerBuild, you have key responsibilities in managing projects and team members within your designated space. This guide will walk you through your main tasks and how to perform them effectively.

## Key Responsibilities

1. Creating projects
2. Managing space-level access control
3. Overseeing projects within the space

## Creating Projects in Your Space

You can create projects in three ways: manually, by importing a YAML configuration, or by copying an existing project.

### Method 1: Manual Creation

![image](https://github.com/user-attachments/assets/22daadad-2377-47f3-9bb7-abc21eb35cb3)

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


For comprehensive project setup instructions, see our [Project Configuration Guide](/for-individuals/project-configuration) which covers:




### Method 2: Import YAML

![image](https://github.com/user-attachments/assets/2223bf0e-d21f-40e8-9720-f85dc3b88464)

For quick project setup, you can import a YAML configuration:

1. Navigate to `Projects/Projects` in the main menu
2. Click "Import YAML" button
3. Select your YAML file
4. Review and confirm the configuration


#### Export Existing Project Configuration

You can export a project's configuration to YAML format for future use:

![image](https://github.com/user-attachments/assets/14e3f0b4-73f1-46bb-ab6b-10463374fe5e)

1. Navigate to `Projects/Projects` in the main menu
2. Find the project you want to export
3. Click the action menu (three dots)
4. Select "Export YAML"
5. The YAML file will be automatically downloaded

> **Tip**: Exporting project configurations is useful for:
> - Creating similar projects quickly
> - Backing up project configurations
> - Sharing project settings across teams
> - Maintaining consistent project setups

#### YAML Format Example

```yaml
name: celerbuild-example-go-dev
env: dev
space: default
repoPath: git@github.com:celerbuild/celerbuild-example-go.git
targetDeployPath: /home/ubuntu/apps
targetDeployWarehousePath: /home/ubuntu/repos
targetWarehouseVersionKeep: 3
serverClusterID: 1
deployMode: branch
deployUser: ubuntu
buildCmds: make build && cd build && tar -zcvf ${LOCAL_PACKAGE_FILE} *
preDeploymentCmds: >-
  PROJECT_DIR="${TARGET_DEPLOYMENT_PATH}/${TARGET_DEPLOYMENT_PROJECT_NAME}"; [
  -d "$PROJECT_DIR" ] && cd "$PROJECT_DIR" && ./stop.sh || echo "Directory
  $PROJECT_DIR does not exist"
postDeploymentCmds: >-
  cd "${TARGET_DEPLOYMENT_PATH}/${TARGET_DEPLOYMENT_PROJECT_NAME}" &&
  ./startzz.sh
numberOfLatestTags: 0
specifyBranches: dev
```

#### Configuration Fields

| Field | Description |
|-------|-------------|
| name | Project name |
| env | Deployment environment (dev/test/staging/prod) |
| space | Space name (default for standard version) |
| repoPath | Git repository SSH URL |
| targetDeployPath | Server deployment path |
| targetDeployWarehousePath | Package storage path |
| targetWarehouseVersionKeep | Number of versions to retain |
| serverClusterID | Target server cluster ID |
| deployMode | Deployment mode (branch/tag) |
| deployUser | Server deployment user |
| buildCmds | Build commands |
| preDeploymentCmds | Pre-deployment commands |
| postDeploymentCmds | Post-deployment commands |
| numberOfLatestTags | Number of latest tags to display (0 for branch mode) |
| specifyBranches | Specified branches for deployment |


### Method 3: Copy Existing Project

![Copy Project](https://github.com/user-attachments/assets/14e3f0b4-73f1-46bb-ab6b-10463374fe5e)

For quick project creation based on an existing project:

1. Navigate to `Projects/Projects` in the main menu
2. Find the project you want to copy
3. Click the action menu (three dots)
4. Select "Copy"
5. The system will create a new project with:
    - A new name (original name with "(copy)" suffix)
    - Same Repository Settings
    - Same Deployment Configuration
    - Same Deployment Commands
    - Same other settings

> **Tip**: After copying, you can modify any settings to match your new project's requirements. This method is particularly useful when:
> - Creating multiple projects with similar configurations
> - Setting up projects for different environments (dev/staging/prod)
> - Creating backup or test versions of existing projects


## Notes About Space Access

The Space selection during project creation is based on your access permissions:
- Only spaces where you have access will be displayed
- If you belong to a single space, it will be pre-selected
- Space permissions are managed by space owners

> **Important**: When you create a new project, you automatically become the Project Owner of that project. As Project Owner, you will have full control over the project's settings, members, and roles. For details about project member management, please refer to the [Project Owner Role](/for-teams/project-owner-role) documentation.

## Best Practices

- Create clear project structures within your space
- Use consistent naming conventions for projects
- Document project configurations
- Ensure proper initial setup of new projects
- Maintain overview of projects within your space