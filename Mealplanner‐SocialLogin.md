
***
# Implementation of Social Login Use Case:
## Description:
Add Google and Facebook login support alongside the existing standard login (username/password), allowing users the flexibility to access the Mealplanner application through their preferred login method.

## Use Cases:
- **Use Case ID:** UC-001
- **Use Case Name:** Register New User<!-- no space: same paragraph -->
- **Actor(s):** Admin
- **Description:** This use case describes the steps an admin takes to register a new user with their emailID to the Mealplanner application.
- **Preconditions:** The admin must be logged in to the Mealplanner Admin application.
- **Main Flow: Admin UI**
	1. Admin clicks on "Register User" button.
	2. System displays a form to input user details - name, emailID, password. 
	3. Admin fills out the form and clicks "Register".
	4. System validates inputs and registers the user to the application with the status set to “Pending” and role defaults to "Client".
- **Postconditions:** 
	- A new user is registered with their emailID.
	- Registered user's data should be viewed in the Users page of Admin UI.
	- The user’s status is set to “Pending” by default to await activation in the application.
	- Admin should have access to edit/delete the users anytime.
	- Registered users should be log-in to the application either with standard login or Social Login.
	- Registered users can create meal-plans with their status being "Pending".
- **Alternate Flow:**
	- A1: System displays appropriate error messages for missing/invalid inputs.
	- A2: If email already exists in the system, display a message: "User/Email already exists".
- **Notes:** 
	- **Status:** _Pending, Active, InActive_
	  - Pending: When the user is registered to the system
	  - Active: When the user logs-in to the application either via standard login or social login.
	  - InActive: When the user leaves the organization (ie., Greener Village).
	- **Role:** _Client, Meal Designer, Admin_
	  - Client: When the user is registered to the system by default 'Client'
	  - Meal Designer / Admin: Admin has access to change the role of the user.

<br>

- **Use Case ID:** UC-002
- **Use Case Name:** Email Bulk Upload
- **Actor(s):** Admin
- **Description:** This use case describes the steps an admin takes to bulk-upload clients to the Mealplanner application
- **Preconditions:** The admin must be logged in to the Mealplanner Admin application.
- **Main Flow: Admin UI**
	1. Admin clicks on "Bulk Upload" button, Bulk Upload modal will be popped-up.
	2. Bulk Upload modal displays a excel or csv template for admin to download and follow that template to bulk-upload emails to the application.
	3. Admin fills out the excel or csv file with the corresponding client emails and their full name in the sheet.
	4. Admin uploads the filled sheet to the Bulk Upload modal.
	5. System validates inputs (full name and email) and verifies email in the application:
		- If the emailID exists in `app.person`, No update required. Temporarily store the emailID in a list and show the list, saying emails already exist.
		- If the emailID doesn't exist in `app.person`, a record should be created in this Person table with status "Pending", role "Client" and `app.private.account` record should not be created.
- **Postconditions:** 
	- New users are registered with their emailID to the application.
	- Bulk Uploaded client data should be viewed in the Users page of Admin UI.
	- The user’s status are set to “Pending” by default to await activation in the application.
	- Admin should have access to edit/delete the users anytime.
	- Users should be log-in to the application either with standard login or Social Login.
	- Registered users can create meal-plans with their status being "Pending".
- **Alternate Flow:**
	- A1: System displays appropriate error messages for missing/invalid inputs (Full Name, EmailID).
	- A2: No Frontend and wiring implementation required. Write a script at backend with the 700 emailIDs shared by Greener Village.
- **Notes:** 
	- **Q/A:** When to create a record in `app.private.account` when the user is created during email bulk-upload.

<br>

- **Use Case ID:** UC-003
- **Use Case Name:** Existing User in the application<!-- no space: same paragraph -->
- **Actor(s):** Developer (Backend)
- **Description:** This use case describes the steps a developer takes to ease the flow for existing users to access the application.
- **Preconditions:** Good choice to perform this operation in the backend by writing script.
- **Main Flow: Backend**
	1. Read the records from Person table with no status and update the status to "Active".
	2. Check the last table in the database that has the timestamp for each user.
	3. Create the record in Session table that records the last `timestamp` and `auth_channel` - (Standard login or Social login) of that user.
	4. If the `auth_channel` is not known - default set to standard login.
- **Postconditions:** 
	- A existing user set to Active along with recording the log in Sessions table.
- **Notes:** 
	- **Q/A:**
	  - How to know the `auth_channel` they used to login.
	  - Should admin have access to this workflow to update existing users status to Active.
	 
<br>

- **Use Case ID:** UC-004
- **Use Case Name:** Login with Google
- **Actor(s):** User
- **Description:** This use case describes the steps a user takes to log in to the Mealplanner application using their registered Google account.
- **Preconditions:**
	- The user must be registered by an admin using their emailID.
	- The user is assigned only one login mode: either Google or Facebook.
	- The new user's initial status in the database is "Pending" for new users, "Active" for existing users.
- **Postconditions:**
	- The user successfully logs in to the Mealplanner application using Google authentication.
	- Upon accepting the Terms & Conditions, the new user's status is updated to "Active".
	- Existing users who have already accepted the Terms & Conditions retain their current status.
- **Main Flow - Meal Planner UI:**
	1. User clicks the "Continue with Google" button on the login page.
	2. The system initiates Google OAuth and authenticates the user's email.
	3. The backend verifies if the email exists in the system.
	4. If valid, access is granted, and the user is redirected to the "Terms & Conditions" page.
	5. User reads and either accepts or rejects the Terms & Conditions:
		a. If the user rejects, they are redirected back to the login page.
		b. If the user accepts and their current status is "Pending", the system updates their status to "Active".
		c. If the user is already Active, no change to status occurs.
	6. The user is granted access to the Mealplanner application dashboard.
- **Alternate Flow:**
	A1: If the email is not registered or the login mode does not match to Google, display an error: "This email is not authorized for Google login."
- **Notes:**
	1. **Q/A:** A registered user can log in only through the assigned login method.
	2. The Terms & Conditions must be accepted to activate the user account firs-time Google login users.

<br>

- **Use Case ID:** UC-005
- **Use Case Name:** Login with Facebook
- **Actor(s):** User
- **Description:** This use case describes the steps a user takes to log in to the Mealplanner application using their registered Facebook account.
- **Preconditions:**
	- The user must be registered by an admin using their Facebook linked email address.
	- The user is assigned only one login mode: either Google or Facebook.
	- The new user's initial status in the database is "Pending".
- **Postconditions:**
	- The user successfully logs in to the Mealplanner application using Facebook authentication.
	- Upon accepting the Terms & Conditions, the new user's status is updated to "Active".
	- Existing users who have already accepted the Terms & Conditions retain their current status.
- **Main Flow - Meal Planner UI:**
	1. User clicks the "Continue with Facebook" button on the login page.
	2. The backend verifies if the email exists in the system and if the login mode assigned is set to Facebook.
	3. If valid, access is granted, and the user is redirected to the "Terms & Conditions" page.
	4. User reads and either accepts or rejects the Terms & Conditions:
		a. If the user rejects, they are redirected back to the login page.
		b. If the user accepts and their current status is "Pending", the system updates their status to "Active".
		c. If the user is already Active, no change to status occurs.
	5. The user is granted access to the Mealplanner application.
- **Alternate Flow:**
	A1: If the email is not registered or the login mode does not match to Facebook, display an error: "This email is not authorized for Facebook login."
- **Notes:**
	1. **Q/A:** A registered user can log in only through the assigned login method.
	2. The Terms & Conditions must be accepted to activate the user account for firs-time Facebook login users.

<br>

- **Use Case ID:** UC-006
- **Use Case Name:** Meal Planner Login<!-- no space: same paragraph -->
- **Actor(s):** User
- **Description:** This use case describes the backend operations to be performed once the user log-in to application
- **Preconditions:** User should have access to the Mealplanner application for their emailID.
- **Main Flow: Meal Planner UI**
	1. User should log-in to the application either with standard login or social login.
	2. If the user logs-in with social login, record the details in the table `app.social_login` for the following details:
		- `provider`: (Google or Facebook).
		- `provider_user_id`: "ans234shdsx" (Created by provider from id token)
		- `access_token`: (expires in 1 hour or so).
		- `refresh_token`: (expires in 6 months).
		- `id_token`: unique jwt token that has user info.
	3. Post creation of record in `app.social_login`, check if the user status is "Pending" in `app.person` table, then update the status to Active.
	3. Create the record in Session table that records the last `timestamp` and `auth_channel` - (Standard login or Social login) of that user.
	4. If the `auth_channel` is not known - default set to standard login.
- **Postconditions:** 
	- A user set to Active along with recording the log in Sessions table.
- **Notes:** 
	- **Q/A:**
	  - The above social_login creation is for first time users of social login. For frequent social login, does the record to be updated?
