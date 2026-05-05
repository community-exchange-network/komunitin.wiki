FAQ for the app including flavors and Admin and End-users sections

[How to add a new user](#How to add a new user)

<a name="How to add a new user"></a># How to add a new user

## Process Overview

In CES, users cannot be directly created by admins. Instead, **anyone can sign up to be a community user, but the administration must manually accept each application**. Here's the workflow:

### Step 1: User Signup
Users sign up as users themselves through the public signup interface. 
- At https://app.ces.community/ select "FIND YOUR COMMUNITY"
- Then the user must find the community they want to join and select "SIGN UP".
- Set their credentials
Enter their name, email and set a password to create their account. They'll need to verify the email.

After the email verification:
- They create a profile with information like name, description, location, and contact details
- They must accept the community terms of use (if configured by the community admin)
- Their request is submitted with a **"pending"** state
- Meanwhile they can login to their account and complete their profile and improve their offers and wants.

### Step 2: Admin Approval 
Once a user request is submitted, admins access the **"Manage Users"** admin interface to approve or reject applications:



This opens the `Manage Users` component where admins see:

#### **User Requests Section** 
- Shows all pending user applications
- For each pending user, admins can:
  - **Accept** the user by clicking the "ACCEPT" button
    - This changes the user's state from `"pending"` to `"active"`
  - **Delete** the application by clicking the "DELETE" button
  - **View details** by clicking on the user entry

#### **Accounts Table Section** 
- Shows all active, disabled, and suspended user accounts
- Displays columns like: Profile image, Account code, Name, State, Balance, Credit limits, and Payment settings
- Admins can:
  - **Edit Profile**: Click the edit icon to modify the user's profile information
  - **Edit Settings**: Click the settings icon to configure account permissions (payments, NFC tags, external transfers, etc.)

### Step 3: User Activation
When an admin clicks **"Accept"** on a pending user:

The user:
- Becomes active in the system
- Gets an account in the community's currency
- Can start making transactions and creating offers/wants

## Key Points

- **No direct creation**: Admins don't create users—they approve signup requests
- **Automatic account creation**: When a user is activated, their account is automatically created in the accounting system
- **Admin notifications**: When a user requests to join, admins receive email notifications with a link to the accounts management page
- **TERMS OF USE**: All users must accept the community's terms of use during signup, if it's configured via community settings by the comunity admin.