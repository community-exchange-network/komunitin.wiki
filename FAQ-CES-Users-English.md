FAQ for CES flavor for end users in English


[How to add a new user](#How-to-add-a-new-user).

[How to Update the Date of Expired "Need"/"Offer" and Re-Post with the New Date](#how-to-update-the-date-of-expired-needoffer-and-re-post-with-the-new-date).


# How to add a new user

(this procedure is confirmed by [@cesbg1](https://github.com/cesbg1))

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
- **TERMS OF USE**: All users must accept the community's terms of use during signup, if it's configured via community settings by the community admin.


***

# How to Update the Date of Expired "Need"/"Offer" and Re-Post with the New Date
(this procedure is not yet confirmed)

## Overview

When you publish an offer or need, you set an expiration date for it. Once that date passes, your post automatically expires and becomes hidden from other members. However, you can easily update the expiration date and make it visible again to your community.

---

## **CES FLAVOR**

### What Happens When a Post Expires?

1. Your **offer** or **want** automatically becomes hidden on the expiration date
2. It no longer appears in community listings where other users can see it
3. You will receive notifications reminding you that your posts are about to expire:
   - 7 days before expiry
   - 24 hours before expiry
   - On the day it expires

### How to Re-Post an Expired Offer or Want

#### **Step 1: Go to the Expired Post**
Navigate to your expired offer or want. You'll notice it appears with reduced visibility and shows an "Expired" label.

#### **Step 2: Click Edit**
Click the **Edit** button (pencil icon) on your post to open the edit form.

#### **Step 3: Update the Expiration Date**
In the form, locate the **"Expiration Date"** field and select a new date when you want your post to expire.

#### **Step 4: Make it Visible (Optional)**
Toggle the **"Published"** switch to **ON** to make your post visible to other users immediately. If you don't toggle this, the post will remain hidden.

#### **Step 5: Save**
Click the **Save** button to apply your changes.

### How the Expiration Date is Calculated

When you re-post (extend) your offer or want, the system automatically suggests a new expiration date based on how long your original post lasted:

| Original Duration | Suggested New Expiration |
|---|---|
| 7 days or less | Extended by **7 days** |
| 8 to 30 days | Extended by **1 month** |
| 31 to 180 days | Extended by **6 months** |
| More than 180 days | Extended by **1 year** |

**Example:**
- You created an offer on January 1, 2026, set to expire on December 31, 2026 (365 days)
- When you extend it, the system automatically suggests December 31, 2027 (1 year later)

### Notifications Can Help

When your posts are about to expire, you'll receive notifications with:
- A direct link to edit the post
- A quick "Extend" action that pre-fills the new expiration date
- An option to hide the post if you don't want to re-post it

---

## Quick Reference

| Action | Steps |
|--------|-------|
| **Find expired post** | Navigate to your profile or check your posts |
| **Edit the post** | Click the Edit (pencil) icon |
| **Change expiration date** | Update the "Expiration Date" field |
| **Make it visible again** | Toggle "Published" to ON |
| **Save changes** | Click Save |

---

**Related Topics:**
- How to create an offer
- How to create a need (Komunitin) / want (CES)
- Understanding post visibility
- Notification settings