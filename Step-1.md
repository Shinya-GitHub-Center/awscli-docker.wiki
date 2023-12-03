# Launch your first AWS account and create an IAM user under the root account

## Required things to create an AWS account
1. Email address
2. Mobile Phone Number (SMS message will be sent to this number upon confirmation)
3. Your real name & home address
4. Credit Card or Debit Card

(This info is at least valid as of Dec 03, 2023)

## Proceed to singing up...
1. Go to [AWS signup page](https://portal.aws.amazon.com/billing/signup), then proceed by referring to [this](https://docs.aws.amazon.com/SetUp/latest/UserGuide/setup-AWSsignup.html) document step by step.

- Some important tips upon signing up...
    - Recommend to choose 'Personal' use.
    - Select SMS(text massage) for the method of getting an authorization code.
    - Select 'Basic Support' for this signing up plan for now.

## Proceed to Management Console sign in page
1. Got to [sign in page](https://docs.aws.amazon.com/SetUp/latest/UserGuide/setup-rootuser.html) and sign in using root user, you can refer to [this](https://docs.aws.amazon.com/SetUp/latest/UserGuide/setup-rootuser.html) as well.

- Some tips upon signing in...
    - Select 'Root User' to sign in

## First things to do at AWS Management Console page

- Enable [2FA](https://docs.aws.amazon.com/SetUp/latest/UserGuide/setup-MFA.html) against currently signing in Root User. I personally recommend to use a smart phone based installation app such as Google Authenticator for 2FA.

- Create a new IAM user :
    1. Go to 'Identity and Access Management (IAM)' dashboard
    2. Select Users, then Create user
    3. Set User name for this IAM user
    4. Check for 'Provide user access to the AWS Management Console'
    5. Select 'I want to create an IAM user' for user type
    6. Select 'custom password' and set your password
    7. Uncheck for 'Users must create a new password at next sign-in', then click 'next'
    8. Select 'Attach policies directly' for now
    9. Check 'AdministratorAccess' to add policy, then click 'next'
    10. Click 'Create User'
    11. Click 'Download .csv file' to store your IAM user's sign-in information
    12. Click 'Return to User List'
    13. Click the currently created IAM user name
    14. Click 'Create access key' at the upper right
    15. Select 'Command Line Interface'
    16. Check 'I understand the above recommendation and want to proceed to create an access key', then click next
    17. Click 'Create access key'
    18. Click 'Download .csv file' to store this access key's information (**this process is very important since this info will not be displayed again!!**)
    19. Click 'Done'

- (I personally don't recommend to enable 'IAM Identity Center', since this is made for single sign-in-oriented philosophy and will bundle and link many things on your account - not good for now for beginners...)

## How to sign in to AWS console (GUI) as a created IAM user

1. Go to the url `https://<your 12 digits root user's account ID>.signin.aws.amazon.com/console`
2. Set the User Name & Password (both for created IAM user)
3. Click Sign in

## How to sign in to Command Line Interface (AWS CLI) as a created IAM user

1. Please use [my repository](https://github.com/Shinya-GitHub-Center/awscli-docker) for AWS CLI
2. Set Access key ID and Secret access key (both are written in the previously downloaded .csv file) into the `.env` file
3. Set your preferred default region to the `.env` file as well.
