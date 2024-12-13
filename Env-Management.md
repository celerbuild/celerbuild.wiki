# Env Management

This guide explains how to manage envs in CelerBuild. Administrators have access to these functions.

## Overview

Envs represent different stages of the deployment process, such as development, testing, staging, and production. They help organize and manage deployment workflows.

## Adding an Env

To add a new env:

1. Navigate to the "Envs" section in the admin panel
2. Click the "New" button
3. Fill in the required information:
- Env Name
4. Click "Create" to add the env

![image](https://github.com/user-attachments/assets/ff6df80e-0a4f-4da2-848d-a72575bb315c)

> ***Note***:
>  Use standard naming conventions like "dev", "test", "staging", and "prod" for clarity.

## Editing an Env

To edit an existing env:

1. Select the env from the list
2. Click "Edit" next to the env name
3. Modify the env details as needed
4. Click "Save" to apply changes

![image](https://github.com/user-attachments/assets/c4ae1538-b40d-4249-99f0-ab5c90dbaff5)

## Deleting an Env

To delete an env:

1. Select the env from the list
2. Click "Delete" next to the env name
3. Confirm the deletion

![image](https://github.com/user-attachments/assets/788f5554-8aa5-44b7-984b-b54ea7c2e0d4)

> ***Warning***:
>    - Envs that are currently used by projects cannot be deleted. Ensure all dependencies are removed before attempting deletion.
>    - Deleting an env is permanent and will affect all associated deployment configurations.

## Best Practices

- Use consistent naming conventions for envs
- Regularly review and update env configurations
- Document any changes to env settings

