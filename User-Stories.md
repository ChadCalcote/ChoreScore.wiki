## **LOGIN**

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### Questions

**Will the user enter a username or an email address to login?**

* User will login via username and password

**What routes should we use for login?**

* User will login via /login route

**Where should the user be redirected after successfully logging in?**

* User will be redirected to the /welcome

**What happens if the user doesn't exist yet?**

* Display a message It's not me, It's you... Need valid login credentials.

**What happens if the user enters the wrong password?**

* Display a message "It's not me, It's you... Valid login credentials needed."

**Should logging in use session-based or use token-based authentication?**

* We will use session-based authentication for now

**Should this include allowing a user to reset their password?**

* Not yet - this could be a great feature to add in the future.

### Acceptance Criteria

1. **Given** that I'm a logged-out user and

* **When** I'm on the /login route

* **Then** there will be a login form with a username and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button

* **Then** at the top of the form, I will see an error message "It's not me, It's you... Valid login credentials needed."

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button

* **Then** at the top of the form, I will see an error message "It's not me, It's you... Valid login credentials needed."

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button

* **Then** I will be redirected to the homepage at the /welcome route

5. **Given** that I am a logged-in user

* **When** I refresh the homepage at the /welcome route

* **Then** I will still be logged in

6. **Given** that I am a logged-out user

* **When** I try to navigate to the homepage at the /welcome route

* **Then** I will be redirected to the /login route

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

### Signup

## Lists

As a **logged-in user**, I want to **be able to create a list of chores** so that **I can keep track of related chores that I can organize in a way that is useful to me.**

**How does a user create a list?**
<br></br>
	-There will be a button that allows the user to create a new list on their dashboard.
**What does a list comprise of?**
<br></br>
 	-A name as well as any chores that the user adds to the list.
**Will the user be able to add existing chores to a list?**
<br></br>
	-By viewing a chore directly, the user should be able to select a list to move it into.
**Will the user be able to delete a list?**
<br></br>
	-The user should be able to delete a list by selecting the list and removing it.

## List Summary

As a **logged-in user**, I want to **be able to see a summary of my lists and how many incomplete tasks are in them** so that I **can see which list still has work to be done.**

**How will the list summary be shown?**

-The lists should have a displayed name as well as how many incomplete chores are left in them. We can potentially have the available chore score to earn in the list displayed as well.
