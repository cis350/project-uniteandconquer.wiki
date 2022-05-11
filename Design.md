# User Stories
## Mobile App Features (14 pts total)
Login / Auth [1]
As a user, I want to enter my phone number/email and password and click the login button, so that I can log in to the system.

Login Lockout [1]
As a user, if I enter the password wrong 3 times within the same hour, I am locked out of my account for an hour.

Forgot Password [1]
As a user, if I forgot my password, I can reset my password by providing both my phone number and email.

View their list of posted items [1]
As a user, I want to view a list of all my posts and the total number of my posts by going to my profile page.

Start a new wish item post [0.5]
As a user, I want to click the post button on the main page, so that I can start a new post and become the owner of the new group.

Add comments to an existing post [1]
As a user, I want to put down comments and click the comment button on the post detail page, so that I can add a comment to that post.

Live Update for Comments [1.5]
As a user, I want to be able to see others' comments updated live when I'm on a particular post's detail page.

Join an existing wish item group [1]
As a user, I want to click the Join button in an existing wish item group, so that I can be a member of that group. (Creates a notification for other group members.)

Leave a wish item group you are in [1]
As a user, I want to click the “leave” button on the group page, so that I can leave the group. (Creates a notification for other group members.)

Receive notifications [1.5]
As a user, I want to see live notifications for group status updates of my groups.

Tag posts [0.5]
As a user, I want to select at least one tag for my new post when creating a post.

Settings - Change Password [1]
As a user, I want to go to the change password tab of the settings page, on which I can reset my password after a second auth validation.

Filter by tags [0.5]
As a user, I want to click the filter button, so that I can filter on the tags of all posts and only see posts with that tag.

Search for items by keyword [1.5]
As a user, I want to enter the keyword and click the search button, so that I can retrieve all relevant posts.


## Web App Features (15.5 pts in total)
Login / Auth [1]
As a user, I want to enter my phone number/email and password and click the login button, so that I can log in to the system.

Login Lockout [1]
As a user, if I enter the password wrong 3 times within the same hour, I am locked out of my account for an hour.

Forgot Password [1]
As a user, if I forgot my password, I can reset my password by providing both my phone number and email.

New user registration [1]
As a user, I want to click the registration button and fill in my info, so that I can register as a new user. 

View their list of posted items [1]
As a user, I want to view a list of all my posts and the total number of my posts by going to my profile page.

Start a new wish item post [0.5]
As a user, I want to click the post button on the main page, so that I can start a new post and become the owner of the new group.

Add comments to an existing post [1]
As a user, I want to put down comments and click the comment button on the post detail page, so that I can add a comment to that post.

Live Update for Comments [1.5]
As a user, I want to be able to see others' comments updated live when I'm on a particular post's detail page.

Join an existing wish item group [1]
As a user, I want to click the Join button in an existing wish item group, so that I can be a member of that group. (Creates a notification for other group members.)

Leave a wish item group you are in [1]
As a user, I want to click the “leave” button on the group page, so that I can leave the group. (Creates a notification for other group members.)

Kick a member in the post [0.5]
As a post owner, I want to click the "kick" button on the group page, so I can kick a member out of the group. (if the user is not the post owner, then he/she cannot kick others.)

Receive notifications [1.5]
As a user, I want to see live notifications for group status updates of my groups.

Tag posts [0.5]
As a user, I want to select at least one tag for my new post when creating a post.

Settings - Change Password [1]
As a user, I want to go to the change password tab of the settings page, on which I can reset my password after a second auth validation.

Filter by tags [0.5]
As a user, I want to click the filter button, so that I can filter on the tags of all posts and only see posts with that tag.

Search for items by keyword [1.5]
As a user, I want to enter the keyword and click the search button, so that I can retrieve all relevant posts.


# User Flow Diagram

## Login / Auth [1]
As a user, I want to enter my username and password and click the login button, so that I can log in to the system.

![Login UserFlow](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%201/User%20Flow/user%20flow%20-%20login.png)

## New user registration (optional) [0.5]
As a user, I want to click the registration button and fill in my info, so that I can register as a new user. 

![Registration UserFlow](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%202/register.png)

## Main page
![Main Page UserFlow](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%201/User%20Flow/main_page.drawio.png)

## Profile Page
![Profile Page User Flow](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%202/User%20Profile%20Page.drawio.png)

## Setting page
![Setting page](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%202/Setting%20userflow.png)

## Chat page
![Chat User Flow](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%202/chat.png)

## Create Post page
![Create Post User Flow](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%202/create_post.png)

## Post Detail Page
![Post Detail Page](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%202/Post_Details_Userflow.drawio.png)

# Sequence diagram

## Login sequence diagram
![Login - sequence](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/Sequence%20diagram%20-%20Login.png)

## Registration sequence diagram
![Registration - sequence](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/Sequence%20diagram%20-%20Registration.png)

## Create Post sequence diagram
![Create Post - sequence](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/Sequence%20diagram%20-%20Create%20Post.png)

## Post Detail sequence diagram
![Post Detail - sequence](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/Sequence%20diagram%20-%20Post%20Detail.png)

## home page display post sequence diagram
![display post](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/homepage_displayPost.jpg)

## profile page display profile sequence diagram
![display profile](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/profilepage_displayProfile.jpg)

## setting page sequence diagram
### updates other than password
![setting page - other than password](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/settingpage_other_than_password.jpg)
### update password
![update password](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/settingpage_updatePassword.jpg)

## Notification
![Notification](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/settingpage_notification.jpg)
## chat page send message sequence diagram
![send message](https://github.com/cis350/project-uniteandconquer/blob/main/Design/Sprint%203/chatpage_sendMessage.jpg)

# Prototypes

[Link For Figma](https://www.figma.com/file/FaiEAzBCA6hfMO6gGxJcZC/Unite-and-Conquer-Prototypes?node-id=0%3A1)

# swaggerHub

[link for swaggerHub](https://app.swaggerhub.com/apis/Unite-and-Conquer/UniteAndConquer/1.0.0#/)