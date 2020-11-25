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
<br>A: Display a message It's not me, It's you... Need valid login credentials.

* **What happens if the user enters the wrong password?**
<br>A: Display a message "It's not me, It's you... Valid login credentials needed."

* **Should logging in use session-based or use token-based authentication?**
<br>A: We will use session-based authentication for now

* **Should this include allowing a user to reset their password?**
<br>A: Not yet - this could be a great feature to add in the future.

### Acceptance Criteria
&nbsp;&nbsp;&nbsp;**Given** that I'm a logged-out user:

1. **When** I'm on the /login route
<br>**Then** there will be a login form with a username and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
<br>**Then** at the top of the form, I will see an error message "It's not me, It's you... Valid login credentials needed."

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
<br>**Then** at the top of the form, I will see an error message "It's not me, It's you... Valid login credentials needed."

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
<br>**Then** I will be redirected to the homepage at the /welcome route

5. **When** I try to navigate to the homepage at the /welcome route
<br>**Then** I will be redirected to the /login route

&nbsp;&nbsp;&nbsp; **Given** that I am a logged-in user:
1. **When** I refresh the homepage at the /welcome route
<br>**Then** I will still be logged in



## **SIGNUP**

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access ChoreScore**.

### Questions

**Will the user enter a username and an email address to signup?**

* Yes the user will be required to have a valid email address and create a new username when signing up.

**Will we confirm their password during signup?**

* Yes we will verify the password with a confirm password field.

**What routes should we use for signup?**

* The user will be redirected to /signup route

**Where should the user be redirected after signup?**

* The user will be redirected to /welcome route

**What happens if the user with the username or email already exists?**

* The user will be provided with an error message stating the email and/or password already exists.

**What happens if the user enters the wrong password confirmation?**

* The user will be provided with an error message stating the passwords do not match.

### Acceptance Criteria

1. Given that I'm a user who has not signed up yet and

When I'm on the /signup route

Then there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.

2. When I try to fill out the form with an email or username that already exists with a valid password
## **DEMO USER**

### Questions

**What can a Demo User do?**

### Acceptance Criteria

**Given** that I am a recruiter

* **When** I push the demo button

* **Then** I will be logged into a pre-seeded account


### Signup

## **LOGOUT**

### Questions

### Acceptance Criteria

## **ACCOUNT**
### Questions<br />
**What will be the route for this page?**<br />
* This page will be found at /account<br />
**Does the user have to be logged in to see this page?**<br />
* Yes, the user will need to be logged in.<br />
**Where will the user access this page?**<br />
* This page is accessible from the main task list page, via a 'account' link in the upper righthand corner.<br />
**Will the user have a separate Account page?**<br />
* The user will be taken to a separate page that pops up with their account information<br />
**What will the account page be called?**<br />
* The account page will be called 'Account'<br />
**What will the user be able to do on the Account page?**<br />
* The user will be able to view their point balance, their username, their chosen Reward, and change their password.<br />
**Will users be able to change their user name?**<br />
* Not for the time being, although this is functionality that would be great for the future.<br />
**Will users be able to change their password on this page?**<br />
* Yes, users should be able to change their password. This is an important feature for security reasons.<br />
**Will users be able to navigate to their Rewards page from here?**<br />
* Clicking on the title of their reward should take them to the Rewards page.<br />

### Acceptance Criteria<br />
1. **Given** that I'm a logged-out user, and
* **When** I try to access an Account page
* **Then** I will be redirected to '/'.
2. **Given** that I'm a logged-in user who wishes to view my Account details, and
* **When** I'm on the account page
* **Then** I will see my own account.
3. **Given** that I'm a logged-in user who wishes to view my Account details, and
* **When** I click on the 'account' link in the upper righthand corner
* **Then** I will be routed to /account
4. **Given** that I'm a logged-in user who wishes to view my Account, and 
* **When** I click on the 'Account' link
* **Then** I will be sent to a separate page (not a modal)
5. **Given** that I'm a logged-in user who wishes to view my Account details, and
* **When** I visit my 'Account' page, 
* **Then** I will be able to view my username, chosen Reward, and point balance
6. **Given** that I'm a logged-in user who wishes to change my password, and
* **When** I visit my 'Account' page,
* **Then** I will be able to change my password
7. **Given** that I'm a logged-in user who wishes to view more about my chosen Reward, and
* **When** I visit my 'Account' page,
* **Then** I would like to be able to click on my Reward to view more information about it on a separate page


## Lists

As a **logged-in user**, I want to **be able to create a list of chores** so that **I can keep track of related chores that I can organize in a way that is useful to me.**

**How does a user create a list?**
* There will be a button that allows the user to create a new list on their dashboard.
**What does a list comprise of?**
* A name as well as any chores that the user adds to the list.
**Will the user be able to add existing chores to a list?**
* By viewing a chore directly, the user should be able to select a list to move it into.
**Will the user be able to delete a list?**
* The user should be able to delete a list by selecting the list and removing it.

## List Summary

As a **logged-in user**, I want to **be able to see a summary of my lists and how many incomplete tasks are in them** so that I **can see which list still has work to be done.**

**How will the list summary be shown?**
* The lists should have a displayed name as well as how many incomplete chores are left in them. We can potentially have the available chore score to earn in the list displayed as well.


## **Chores**<br />
### Questions<br />

** What will be the route for this page?**<br />
* This page will be found at /lists/listId/chores<br />
** Can a user view all of their Chores without them being sorted into individual Lists?**<br />
* Yes, the user will be able to view an unsorted list of Chores.<br />
** How will a user add a new Chore?**<br />
* A user will click on a list to add a Chore to that list, and there will be a text bar with an "add a Chore" placeholder prompt<br />
* When the user clicks into the text bar and starts typing, the "Add Chore" button will appear.<br />
** Will the page refresh when a user adds a new Chore?**<br />
* No, because that would be a poor user experience<br />
** What happens if a user tries to add an empty/blank Chore to a list?**<br />
* The user will not be able to, because the "Add a Chore" button will be disabled until they start typing.<br />
** How will the user know what Chore they are editing?**<br />
* The active Chore will become highlighted in yellow when they click on it.<br />
** How will a user mark a Chore as complete?**<br />
* There will be a checkmark button at the top of the list that, when clicked, marks the active Chore as done.<br />
** Will a user be able to add Notes to a Chore?**<br />
* This is something to discuss in the group. It means adding an additional table column to Chores.<br />
** Can a user assign a Due Date to a Chore?**<br />
* This is something to discuss in the group. It means adding an additional table column to Chores, and potentially more sidebar links, as well as additional sorting functions.<br />
** Can a user edit a Chore name?**<br />
* A user can edit a Chore name.<br />
** Can a user delete a Chore?**<br />
* Yes, a user can delete a Chore.<br />
** Can a user recover a deleted Chore?**<br />
* Not at this time.<br />
** Where will a user assign a Chore's point value?**<br />
* A user will assign a Chore's point value when adding the Chore.<br />
** Will a Chore value be required?**<br />
* No, it is optional.<br />
** Will a user be able to see completed Chores?**<br />
* Yes, users can see completed Chores.<br />

### Acceptance Criteria<br />
1. **Given** that I'm a logged-out user, and<br />
* **When** I try to access the Chores page<br />
* **Then** I will be redirected to '/'.<br />
2. **Given** that I'm a logged-in user, and<br />
* **When** I try to access a list's Chores,<br />
* **Then** I will be sent to /list/listId/chores without the entire page refreshing.<br />
3. **Given** that I'm a user who wishes to view a list's Chores,<br />
* **When** I click on a list<br />
* **Then** I will see that list's Chores.<br />
4. **Given** that I'm a user who wishes to view an individual chore, and<br />
* **When** I click on that Chore,<br />
* **Then** I will be sent to /list/listId/choreId<br />
5. **Given** that I'm a user who wishes to add a Chore,<br />
* **When** I click on the "Add Chore" text bar,<br />
* **Then** the "Add Chore" button appears.<br />
6. **Given** that I'm a user who wishes to add a Chore,<br />
* **When** I attempt to add a blank Chore,<br />
* **Then** I cannot because the "Add Chore" button is grayed out.<br />
7. **Given** that I'm a user who wishes to add a Chore,<br />
* **When** I click on the "add Chore" text bar and begin typing,<br />
* **Then** the 'Add Chore' button will become clickable.<br />
8. **Given** that I'm a user who wishes to assign a point value to a Chore,<br />
* **When** I create the Chore,<br />
* **Then** I can assign an optional point value to the Chore in a box below the Chore name.<br />
9. **Given** that I'm a user who wishes to edit a Chore,<br />
* **When** I click on the Chore I wish to edit,<br />
* **Then** the Chore becomes highlighted in yellow.<br />
10. **Given** that I'm a user who wishes to edit a Chore,<br />
* **When** I click on the Chore I wish to edit,<br />
* **Then** a modal pops up that allows me to edit that Chore's text.<br />
11. **Given** that I'm a user who wishes to save my Chore edit,<br />
* **When** I click out of the text box containing the Chore name or point value,<br />
* **Then** my edit automatically saves.<br />
12. **Given** that I'm a user who wishes to delete a Chore,<br />
* **When** I click on the Chore and click the Delete button,<br />
* **Then** I am asked to confirm before the chore is deleted.<br />
13. **Given** that I'm a user who wishes to see my incomplete Chores,<br />
* **When** I click on the "Incomplete" tab,<br />
* **Then** I can see my incomplete Chores.<br />
14. **Given** that I'm a user who wishes to see completed Chores,<br />
* **When** I click on the "Completed" tab,<br />
* **Then** I can see my completed Chores.<br />
15. **Given** that I'm a user who wants to see all of my Chores at once,<br />
* **When** I click "All Tasks",<br />
* **Then** I will see all of my Chores, regardless of which List they are in.<br />

