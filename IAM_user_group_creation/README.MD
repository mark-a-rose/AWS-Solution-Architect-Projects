# Project 1 - IAM User and Group Creation
## What I am Building and Why
- This project is the introductory phase of user and group creation
- Will be demonstrating creating a new user and new user group with administrative privileges.
- Will show through pictures and step by step guide of creating a user with administrative privileges so you will not be using the root account for AWS services creation, user creation etc..
- With AWS with the initial creation you create the root user account and this account should only be used for billing purposes and account changes.
- The root account has the highest levels of permissions and should not be used for creating AWS resources, services etc..
- What you should do is create a user or group with administrative rights which allows for high level operations over the AWS account but keeps your billing and payment information separate and secure
- What I will be demonstrating is this process of creating a new user, enabling MultiFactor Authentication on the account, create a group with an Administrative policy attached to it, which will provide administrative privileges to all users in that group.
## Project Walkthrough
- Initial step is to create an AWS account and log into it.
- Here is the AWS account root account dashboard, you know it is the root account because in the upper right hand corner it says root.
![Root Account Dashboard](./imgs/root_console_portal.png)
- We will create a new user to be our admin user so go to the IAM dashboard by searching IAM in the search bar.
  - Something to note is that your IAM database is in the AWS global space, so your IAM database is not locked into a specific region 
- Once you are in the IAM dashboard portal it will look as below, I have already setup an account alias, which is used for a login url which is a specific way that users can log into the AWS account.
- From this screen click Users under the Access Management blade on the left hand side.
![IAM Dashboard](./imgs/IAM_Main_Portal_page.png)
- In the users Portal you will have a users table and it will be empty.  Click the Create user button in the right corner to create a new user.
![IAM Users Portal](./imgs/IAM_Empty_Users_portal.png)
- Here you will be provided with multiple steps to create a new user such as giving the user a name, give them AWS Management Console access, whether to add them to a group etc..
  - for this walk through I will not be adding the user to a group as I will create a group later and then attach the Access policy to the group but this can be done prior to user creation.
  - for this first time though just going through each bit of the process.
- Follow the prompts as provided and make sure to remember the password you provide to the user.
![User Creation Screen 1](./imgs/User_Creation_Screen_1.png)
![User Creation Screen 2](./imgs/User_Creation_Screen_2.png)
![User Creation Screen 3](./imgs/User_Creation_Screen_3.png)
![User Creation Screen 4](./imgs/User_Creation_Screen_4.png)
- Now the user has been created lets add MFA to this account because it will be an admin account and needs the multi factor for security reasons.  In case someone gets access to this users credentials they still need the device to authenticate with the MFA so this is a security hardening technique.  
- To add MFA go to the users portal under IAM and select your new user.
- Select the secuirty credentials tab and under Multi-factor authentication (MFA) select assign MFA device.
- This will guide you through a few screens and you can choose your method of MFA such as Passkey or security key, Authenticator app or hardware token.  I will be using the Authenticator App
- For the Authenticator app scan the QR code and then enter two new security codes from the authenticator app and this step is to allow AWS and the Authenticator app to synchronize.
- Once that is complete you can go back to the user portal and check security credentials and see your device added under the MFA section.
![User Main Portal empty](./imgs/IAM_User_markr_main_portal.png)
![User Security Tab](./imgs/IAM_User_markr_security_portal.png)
![MFA step 1](./imgs/IAM_User_markr_mfa_portal.png)
![MFA step 2](./imgs/IAM_User_markr_mfa_device_setup.png)
![User portal with MFA](./imgs/IAM_User_markr_main_portal_with_mfa.png)
- Now next login as this new user using the Portal Alias to login and this will require you to use the MFA.
![New Session Login](./imgs/new_session_login_page.png)
- When you login with this user and go to the IAM portal you will notice a lot of permissions errors. This is because every user created in IAM has no access permissions by default for security reasons.  We must provide this user admin permissions in order for them to have permissions and access like an admin.
![No Access user dashboard](./imgs/IAM_markr_no_permissions.png)
- We will use our root account again to set up the admin group and to attach the admin policy to this group.
- Once logged in with the root account to create the admin group go to the IAM dashboard and then under Access Management click Create group in the upper right hand corner which we will name the group, Administrators, add our user to the group and Attach AdminstratorAccess permission policy to the group
- This permission policy allows for Admin level access to all users that are in this group.
- Since permission policies can be inline, meaning applied to a single user or it can be managed where a policy can be attached to multiple users, groups or roles.
![Empty Group](./imgs/IAM_groups_no_groups.png)
![Create Admin Group](./imgs/IAM_create_admin_group.png)
- Once this is set you can log back in with your user you created and see the permission denied errors are now gone.
- You can verify by going to user groups and see that you can access this portal.
![Access Update](./imgs/IAM_markr_access_update.png)
