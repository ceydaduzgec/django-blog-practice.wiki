## Table of Content:

1- Glossary

2- Requirements

3- Elicitation Questions

4- Scenerios

***

## 1 - Glossary:

**Admin:** The user role for people who has all authorization to use admin panel to make changes on the database including deleting glimpses and users, changing user roles. 

**Discover:** The page for list of recommended glimpses for the specific user.

**Feed:** The page for list of followed user's glimpses.

**Glimpse:** A glimpse is a collection of data in a certain format that consists of a title, description, URL and category.

**Guest:** A user role for people who doesn't log in to the system.

**Space:** A collective place for a group of people to talk about certain topics and moderated by the admin of the group.

**Space Admin:** The admin role only for a specific space.

**Registered User:** A user role for people who loges in to the system after signing up.





***
## 2 - Requirements

## Functional Requirements:

### User Requirements:

- Users should be able to register with an email and a password.
- Users should be able to login with the email and password they had registered.
- Users should be able to change their password using their e-mail address and old password.
- Users should be able to change their password via a link sent to their registered e-mail by the system.
- Users should be able to sign out from the system.
- Users should be able to create their own account and fill their personal information.
- Users should be able to update their accounts.
- Users should be able to report inappropriate glimpses and users.
- Users should be able to set the information in their account to be public or private or draft.
- Users are able to set their privacy for each glimpse.
- Users are able to delete their accounts.
- Users should be able to create, edit and delete glimpses.
- Users should be able to tag glimpses.
- Users should be able to select category of glimpse while creating.
- Users should be able to view the glimpses they created and liked.
- Users should have draft box to save unfinished glimpses.
- Users should be able to like or dislike glimpses.
- Users should be able to add comments to the comment section of the glimpses.
- Users should be able to edit and delete their comments.
- Users should be able to follow other users activities.
- Users should be able to view the glimpses of people they follow.
- Users should be able to filter the glimpses on the feed by category.
- Users should be able see recommendations page.
- Users should be provided with recommendations based on their preferences and restrictions.
- Users should be able to search for other users or glimpses.
- Users should have a feed where they can see their daily, weekly activities.

### System Requirements:
- The system should allow three kind of users to surf: admin, registered, guest.
- The system should require email confirmation on signup.
- The system should provide users with a password recovery mechanism.
- The system should recommend glimpses to users.
- The system should be available in all languages.
- The system should have a web application.
- The system should keep passwords, encrypted in the database.

## Functional Requirements:
### System Requirements:
- Libraries and packages shouldn't have a security vulnerability.
- The system should use encryption to store passwords.


***
## 3 - Elicitation questions
- What's the problem or need that this application will address?
- Who are the stakeholders in this project?
- On which platform will the application run (is it a mobile/web application)?
- Should this application be responsive to mobile?
- How many people are expected to use this application?
- Who can join the system?
- What will be the contents of the "my account" section?
- What will happen in case of misconduct, abuse, or disagreement?
- Is there a ban or report system? How does it work?
- Can users recover their passwords?
- Does system access to the location of the user?
- What will be the sections in the app that users can navigate?
- Does the app have a friendship/following mechanism among profiles?
- How can the users have ownership of their own data?
- How can the users interact with the glimpses?
- How many glimpse categories there will be?
- Can users create new category types?
- Is there any similar app?
- How will the users interact with each other?
- Is there an admin role? What admin can do and can't?

***
## 4 - Scenerios
Suzan is an academic researcher who is passionate about collecting information from the social media. She likes to connect with her social network and interact with them, she chats with new people online. And she also likes to participate in physical meetings about her interest areas. She wants to create an online archive for herself to share with her network. But since she is using so many different social media platforms, she needs to store the information on different app's databases. She want to use only one app with her own database. 
   - As a user, Suzan wants to have ownership of her own data.
   - As a user, Suzan wants to discover more people with the same interest areas.
   - As a user, Suzan wants to meet with people.


Ceyda is a procrastinator who likes to waste time on social media when she have to work instead. She sees a lot of glimpses unrelated to her. She also likes to create archive for cafes, restaurant and art galleries she want to visit but always gets lost in the apps and can't find anything that she saves in the sea of glimpses.
   - As a user, Ceyda wants to organize her archive in a logical structure. 
   - As a user, Ceyda wants to see related glimpses with the locations she saved.
   - As a user, Ceyda wants to see only the glimpses that are in the interest area of hers.


Miray is a remote-worker who want to discover new cafes to work around her. Even though she saves a lot of locations while she is surfing on the web, she can't find their locations instantly.
   - As a user, Miray wants to see the cafes that she saved near her.
   - As a user, Miray want to discover new cafes based on the ones she likes.