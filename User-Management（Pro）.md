# User Management

> ***Note***:
> User management is a Pro Version feature. Standard Version only supports a single admin user.

This guide explains how to manage users in CelerBuild. Only administrators have access to these functions.

## User List

The user list displays all users in the system with the following information:
- Username
- Email
- User Type (Admin/User)
- Status (Active/Disabled)
- Actions

Users can be searched by username or email using the search bar.

![image](https://github.com/user-attachments/assets/09ec0a8e-499f-49c4-9195-06a82fa34749)


## Creating Users

To create a new user:

1. Click the "New" button in the top-right corner
2. Fill in the required information:
- Username
- Email
- Password
3. Click "Create" to add the user

![image](https://github.com/user-attachments/assets/0f6989bd-b92e-4770-bde9-946b065a3a88)

> ***Note***:
> New users are created with regular user permissions by default and "Active" status.


## Managing User Permissions

### Promoting to Admin
To grant admin privileges:
1. Click the "..." (more actions) button next to the user
2. Select "Set as Admin"

![image](https://github.com/user-attachments/assets/1afb39b3-ed10-48b4-b961-bc1fd2701ba0)

### Removing Admin Rights
To remove admin privileges:
1. Click the "..." button next to the admin user
2. Select "Remove Admin"

![image](https://github.com/user-attachments/assets/99745575-5236-4e35-bfe8-637e5f0b6d19)

> ***Warning***:
>     Be careful when managing admin rights. There should always be at least one admin user in the system.


## Managing User Status

### Disabling Users
To temporarily prevent a user from accessing the system:
1. Click the "..." button
2. Select "Disable User"

![image](https://github.com/user-attachments/assets/1edfce80-debd-4b11-a642-3c869d436919)

### Enabling Users
To re-enable a disabled user:
1. Click the "..." button
2. Select "Enable User"

![image](https://github.com/user-attachments/assets/ab781f77-d206-41a0-a221-b8a1c1364c72)


## User Account Management

### Reset Password
To reset a user's password:
1. Click the "..." button
2. Select "Reset Password"
3. Enter and confirm the new password
4. Click "Save" to apply the changes

![image](https://github.com/user-attachments/assets/5df845ad-1f17-43ec-9459-77d71095a265)


### Delete User
To permanently remove a user:
1. Click the "..." button
2. Select "Delete"
3. Confirm the deletion

![image](https://github.com/user-attachments/assets/44a6ac08-f6d3-4abc-85c8-341a905e304d)

<Callout type="warning">
    User deletion is permanent and cannot be undone. Make sure to backup any important user data before deletion.
</Callout>

## Best Practices

- Regularly review user accounts and permissions
- Disable unused accounts instead of deleting them if you might need them later
- Use clear username conventions
- Keep admin privileges limited to necessary personnel only
- Document any changes to user permissions