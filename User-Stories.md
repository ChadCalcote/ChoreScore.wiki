## **LOGIN**

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### Questions

* **Will the user enter a username or an email address to login?**
<br/>A: User will login via username and password

* **What routes should we use for login?**
<br>A: User will login via /login route

* **Where should the user be redirected after successfully logging in?**
<br>A: User will be redirected to the /welcome

* **What happens if the user doesn't exist yet?**
<br>A: Display a message "It's not me, It's you... Need valid login credentials."

* **What happens if the user enters the wrong password?**
<br>A: Display a message "It's not me, It's you... Need valid login credentials."

* **Should logging in use session-based or use token-based authentication?**
<br>A: We will use session-based authentication for now

* **Should this include allowing a user to reset their password?**
<br>A: Not yet - this could be a great feature to add in the future.

### Acceptance Criteria
**Given** that I'm a logged-out user:

1. **When** I'm on the /login route
<br>**Then** there will be a login form with a username and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
<br>**Then** at the top of the form, I will see an error message "It's not me, It's you... Valid login credentials needed."

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
<br>**Then** at the top of the form, I will see an error message "It's not me, It's you... Valid login credentials needed."

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
<br>**Then** I will be redirected to the Welcome Page at the /welcome route

5. **When** I try to navigate to the Welcome Page at the /welcome route
<br>**Then** I will be redirected to the /login route

**Given** that I am a logged-in user:
1. **When** I refresh the Welcome Page at the /welcome route
<br>**Then** I will still be logged in

<br>

## **SIGNUP**

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access ChoreScore**.

### Questions

* **Will the user enter a username and an email address to signup?**
<br>A: Yes, the user will be required to have a valid email address and create a new username when signing up.

* **Will we confirm their password during signup?**
<br>A: Yes, we will verify the password with a confirm password field.

* **What routes should we use for signup?**
<br>A: The user will be redirected to /signup route

* **Where should the user be redirected after signup?**
<br>A: The user will be redirected to /welcome route

* **What happens if the user with the username or email already exists?**
<br>A: The user will be provided with an error message stating the email and/or username already exists.

* **What happens if the user enters the wrong password confirmation?**
<br>A: The user will be provided with an error message stating the passwords do not match.

### Acceptance Criteria

**Given** that I'm a user who has not signed up yet:

1. **When** I'm on the /signup route
<br>**Then** there will be a signup form with an email, username, password, and confirm password field and a "Sign Up" button to submit the form.

2. **When** I try to fill out the form with an email or username that already exists with a valid password and press the "Sign Up" button
<br>**Then** at the top of the form, I will see a message that reads, "The email or username you provided is already in use for an exisiting account."

3. **When** I try to fill out the form with a password shorter than 6 characters and press the "Sign Up" button
<br>**Then** at the top of the form, I will see a message that reads, "Password must be at least 6 characters long."

4. **When** I try to fill out the form with a valid email, username, and password and press the "Sign Up" button
<br>**Then** I will be redirected to the welcome page at the /welcome route.

5. **Given** that I am a user that just signed up
<br>**When** I refresh the welcome page at the /welcome route
<br>**Then** I will still be logged in

## **DEMO USER**

As a **Demo User**, I would like to have **full access to the features of the website** in order to have a full understanding of what the **application** is capable of.

### Questions

* **What can a Demo User do?**
<br>A: A Demo User will have full access to the website as a normal user would. They will be able to add chores to their own lists, score points towards their next reward, and view a list of available rewards.

* **Does a Demo User have to sign up?**
<br>A: A Demo User will not have to go through the sign up form and register. The demo setup will forgo this step to allow the user to experience the website in full.

* **What is the goal of setting up a Demo User feature?**
<br>A: We would like viewers of our website who are interested in our application to be able to experience the full functionality of our website before fully committing and going through the signup process.

### Acceptance Criteria

**Given** that I am a Demo User:

1. **When** I push the demo button
<br>**Then** I will be logged into a pre-seeded account and have full access to the ChoreScore website.

## **LOGOUT**

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information to the rest of the users on this device.**

### Questions

* **How do I logout as a logged-in user?**
<br>A: A button will be available on the navigation bar to logout of the current session.

* **Where will the user be redirected after logging out?**
<br>A: The user will be redirected to the homepage('/') after logging out.


### Acceptance Criteria

**Given** that I am a Logged In User:

1. **When** I am viewing any page
<br>**Then** I will be able to locate the logout button in the navigation bar.

2. **When** I click on the logout button
<br>**Then** I will be logged out of my account and will no longer have full access to the ChoreScore website and be redirected to the homepage.

<br>

## ACCOUNT

As a **logged-in user**, I want to be able to **review my account information**, such as my **email**, **username**, **points** and **rewards**.

### Questions
* **What will be the route for this page?**
<br>A: This page will be found at /account

* **Does the user have to be logged in to see this page?**
<br>A: Yes, the user will need to be logged in to view this page.

* **Where will the user access this page?**
<br>A: This page is accessible from the Welcome page, via a 'account' link in the upper righthand corner.

* **Will the user have a separate Account page?**
<br>A: The user will be taken to a separate page that pops up with their account information.

* **What will the account page be called?**
<br>A: The account page will be called 'Account'.

* **What will the user be able to do on the Account page?**
<br>A: The user will be able to view their point balance, username, and claimed Rewards. The user will also be able to change their password here.

* **Will users be able to change their username?**
<br>A: Not for the time being, although this is functionality that would be great for the future.

* **Will users be able to change their password on this page?**
<br>A: Yes, users should be able to change their password. This is an important feature for security reasons.

* **Will users be able to navigate to their Rewards page from here?**
<br>A: Clicking on the title of their reward should take them to the Rewards page.

### Acceptance Criteria
**Given** that I'm a logged-out user:
1. **When** I try to access an Account page
<br>**Then** I will be redirected to '/'.

**Given** that I'm a logged-in user
1. **When** I wish to view my Account details, and I'm on the account page
<br>**Then** I will see my own account.

2. **When** I wish to view my Account details, and I click on the 'Account' link in the upper righthand corner
<br>**Then** I will be routed to /account.

3. **When** I wish to view my Account, and I click on the 'Account' link
<br>**Then** I will be sent to a separate page (not a model).

4. **When** I wish to view my Account details, and I visit my 'Account' page, 
<br> **Then** I will be able to view my username, chosen Reward, and point balance.

5. **When** I wish to change my password, and I visit my 'Account' page,
<br> **Then** I will be able to change my password.

6. **When** I wish to view more about my chosen Reward, and I visit my 'Account' page,
<br> **Then** I would be able to click on my Reward to view more information about it on a separate page
<br>

## LISTS

As a **logged-in user**, I want to **be able to create a list of chores**, 
<br>so that **I can keep track of related chores that I can organize in a way that is useful to me.**

### Questions

* **How does a user create a list?**
<br>A: There will be a "Create" button that allows the user to create a new list on their dashboard.

* **What does a list comprise of?**
<br>A: A name as well as any chores that the user adds to the list.

* **Will the user be able to add existing chores to a list?**
<br>A: By viewing a chore directly, the user should be able to select a list to move it into.

* **Will the user be able to delete a list?**
<br>A: The user should be able to delete a list by selecting the list and removing it with the "Delete List" button.
<br>

* **What if a user creates a chore that is not assigned to a list?**
<br>A: The user has a default list which houses any chores that are not organized to a more specific list.
<br>

### Acceptance Criteria

**Given** that I'm a logged-in user:

1. **When** I am on my dashboard, I can click on the "Create List" button to create a new chore list.
<br> **Then** I am prompted to fill out the relevant information, such as the name of the list and a description of that list.

2. **When** I have a list open, I can click on the "Delete List" button to delete a chore list.
<br> **Then** I am prompted to confirm I want to delete the list, so I don't accidentally do so.

3. **When** I select a chore, 
<br> **Then** it will have an option for me to add it to a list via a dropdown list.

## LIST SUMMARY

As a **logged-in user**, I want to **be able to see a summary of my lists and how many incomplete tasks are in them**, 
<br>so that I **can see which list still has work to be done.**

### Questions

* **How will the list summary be shown?**
<br>A: The lists should have a displayed name as well as how many incomplete chores are left in them. We can potentially have the available chore score to earn in the list displayed as well.
<br>

### Acceptance Criteria

**Given** that I'm a logged-in user:

1. **When** I am on my dashboard, 
<br> **Then** I will see a list of all of the chore lists on one side of the page.

2. **When** I look at my lists,
<br> **Then** I will see the name of each list and how many tasks are incomplete in them. In the future, we can implement bonus points for completing a list.

## **SEARCH**

As a **logged-in user**, I would like to be able to **search through all of my lists for a certain chore.**

### Questions

* **Where will the search be located on the webpage?**
<br>A: The search bar will be rendered at the top of the page.

* **What will be the visual features indicating it is the search bar?**
<br>A: The search bar will include a magnifying glass icon and placeholder text indicating the user to begin their search here.

* **What is the purpose of the search bar?**
<br>A: The user will utilize the search bar in order to find a specific result, that being a chore or list that they have stored. The search bar will return result(s) that includes any of the keyword that the user provided as input.

### Acceptance Criteria

**Given** that I'm a logged-in user: 

1. **When** I’m on the /welcome route
<br>**Then** I will have access to the search bar at the top of my page.

2. **When** I use the search bar feature searching for "sweep"
<br>**Then** The search bar will return all results (my chores) that include the keyword "sweep".

**Given** that I'm a logged-out user: 
1. **Then** I will not have access to the /welcome route which includes the search bar feature.

## CHORES

As a **logged-in user**, I would like to be able to **view and add chores to my chore lists** to keep me organized and on track.

### Questions

* **What will be the route for this page?**
<br>A: This page will be found at /dashboard

* **Can a user view all of their Chores without them being sorted into individual Lists?**
<br>A: Yes, the user will be able to view an unsorted list of Chores.

* **How will a user add a new Chore?**
<br>A: A user will click on a list to add a Chore to that list, and there will be a text bar with an "Add a Chore" placeholder prompt
<br>When the user clicks into the text bar and starts typing, the "Add Chore" button will appear.

* **Will the page refresh when a user adds a new Chore?**
<br>A: No, the page will not refresh. It will add the chore to the list via AJAX.

* **What happens if a user tries to add an empty/blank Chore to a list?**
<br>A: The user will not be able to, because the "Add a Chore" button will be disabled until they start typing.

* **How will the user know what Chore they are editing?**
<br>A: The active Chore will become highlighted when they click on it.

* **How will a user mark a Chore as complete?**
<br>A: There will be a checkmark button at the top of the list that, when clicked, marks the active Chore as completed.

* **Will a user be able to add Notes to a Chore?**
<br>A: This is something to discuss in the group. It means adding an additional table column to Chores.

* **Can a user assign a Due Date to a Chore?**
<br>A: This is something to discuss in the group. It means adding an additional table column to Chores, and potentially more sidebar links, as well as additional sorting functions.

* **Can a user edit a Chore name?**
<br>A: A user can edit a Chore name via an Edit Chore button.

* **Can a user delete a Chore?**
<br>A: Yes, a user can delete a Chore via a Delete Chore button.

* **Can a user recover a deleted Chore?**
<br>A: No, this feature is unavailable at this time.

* **Where will a user assign a Chore's point value?**
<br>A: A user will assign a Chore's point value when adding the Chore.

* **Will a Chore point value be required?**
<br>A: No, it is optional.

* **Will a user be able to see completed Chores?**
<br>A: Yes, users can see completed Chores.

### Acceptance Criteria<br />
**Given** that I'm a logged-out user: 
1. **When** I try to access the Chores page
<br>**Then** I will be redirected to '/'.

**Given** that I'm a logged-in user: 
1. **When** I try to access a list's Chores,
<br> **Then** I will be sent to /dashboard without the entire page refreshing.

2. **When** I wish to view a list's Chores, and I click on that list
<br>**Then** I will see that list's Chores.

3. **When** I wish to view an individual chore, and I click on that Chore,
<br> **Then** I will be sent to /dashboard without the page refreshing

4. **When** I wish to add a Chore, and I click on the "Add Chore" text bar and begin typing,
<br> **Then** the "Add Chore" button appears.

5. **When** I wish to add a Chore, and I attempt to add a blank Chore,
<br> **Then** I cannot because the "Add Chore" button is unavailable until text is inputted.

6. **When** I wish to add a Chore, and I click on the "Add Chore" text bar and begin typing,
<br> **Then** the 'Add Chore' button will become clickable.

7. **When** I wish to assign a point value to a Chore, I create the Chore,
<br> **Then** I can assign an optional point value to the Chore in a field below the Chore name.

8. **When** I wish to edit a Chore, and I click on the Chore I wish to edit,
<br> **Then** the Chore becomes highlighted.

9. **When** I wish to edit a Chore, I click on the Chore I wish to edit,
<br>**Then** a modal pops up that allows me to edit that Chore's text.

10. **When** I wish to save my Chore edit, and I click out of the text box containing the Chore name or point value,
<br> **Then** my edit automatically saves.

11. **When** I wish to delete a Chore and I click on the Chore and click the Delete button,
<br> **Then** I am asked to confirm before the chore is deleted.

12. **When** I wish to see my incomplete Chores, and I click on the "Incomplete" tab,
<br> **Then** I can see my incomplete Chores.

13. **When** I wish to see completed Chores, and I click on the "Completed" tab,
<br> **Then** I can see my completed Chores.

14. **When** I want to see all of my Chores at once, and I click "All Tasks",
<br>**Then** I will see all of my Chores, regardless of which List they are in.
<br>

## BONUS - SEE ALL THE REWARDS
As a **logged-in user**, I want to **see all the rewards that I can redeem as a list on the reward page**, so that **I can use my points to redeem a reward**.

### Questions
* **Will the user be able to see their reward points on the rewards page?**
<br>A: Yes, the user's total points will be displayed on this page. 

* **Will the user be able to reorder the reward list by descending or ascending order of the rewardValue?**
<br>A: not yet, this will be a future feature.

* **Will the user be able to see the description of a reward on the list?**
<br>A: Yes, the users will be able to view the details of a reward.

* **Will the user be able to search a reward in a search box?**
<br>A: not yet, this will be a future feature.

* **Will we allow the user to edit a reward after the reward being created?**
<br>A: Yes, the user can click on an EDIT button to begin their edits. 

* **Will we allow the user to delete a reward after the reward being created?**
<br>A: Yes, the user can click on a DELETE button to delete their reward entry. 

* **What happens if the user clicks on the redeem button?** 
<br>A: There will be a congratulations message. The redeemed reward entry will be removed from the list. The corresponding reward value points will be subtracted from the user’s points. 

* **What happens if the user tries to redeem a reward with insufficient points?**
<br>A: A message will be displayed indicating “Sorry, you don’t have enough points. Do more Chores!”


### Acceptance Criteria
**Given** that I'm a logged-in user: 

1. **When** I’m on the /rewards route
<br>**Then** there will be a list of rewards.

2. **When** I try to add a new reward
<br>**Then** there will be an ADD button and I will be redirected to the add-reward page at the /rewards/add route.

3. **When** I try to edit my reward
<br>**Then** there will be an EDIT button and when I click on it, I will be redirected to the add-reward page at the /rewards/add route with prefilled data. 

4. **When** I try to delete a reward
<br>**Then** there will be an DELETE button and when I click on it, the reward will be deleted from the list

5. **When** I try to redeem a reward
<br>**Then** I will see a REDEEM button next to the reward entry. 

6. **When** I try to go back to my home page
<br>**Then** I will see a HOME button that I can click on, which will bring me back to the home page. 
<br>

## BONUS - ADD A REWARD
As a **logged-in user**, I want to **create a reward via a form** so that **I can add that reward to the reward list**. 

### Questions
* **What fields are on the create-reward form?**
<br>A: Reward name, points of the reward, description of the reward.

* **Will the user be able to see the other rewards on this page?**
<br>A: No, this page will not display the rewards list. 

* **Will the user be able to see how many points they have on this page?**
<br>A: Yes, they will be able to see their total points. 

* **Is the user going to get hints about what to input for each field?**
<br>A: Yes, for each field, there will be placeholder text to indicate what the expected data is.

* **What happens if the user input invalid data?**
<br>A: An specific message for each error will be displayed. 

* **Will the user be allowed to save their input and continue the adding process later?**
<br>A: No, but the user is allowed to edit the reward after the reward being created. 

* **Will the user be able to clear their input and restart?**
<br>A: No, unfortunately they will have to do itt manually.  

### Acceptance Criteria
**Given** that I'm a logged-in user: 
1. **When** I try to type in information about the reward I want to add
<br>**Then** I will see different input fields for me to put my information in. 

2. **When** I finish adding the reward information
<br> **Then** I will see an ADD button, and when I click on it, my reward entry will be saved. And I’ll be redirected back to the reward list page at /rewards route.

3. **When** I try to cancel adding a new reward
<br>**Then** I will see a CANCEL button, and when I click on it, my input will not be saved and I’ll be redirected back to the reward list page at /rewards route.

4. **When** I try to go back to my home page
<br> **Then** I will see a HOME button that I can click on, which will bring me back to the home page.
<br>
