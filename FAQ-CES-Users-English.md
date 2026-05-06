FAQ for CES flavor for end users in English


[How to add a new user](#How-to-add-a-new-user).

[How to Update the Date of Expired "Need"/"Offer" and Re-Post with the New Date](#how-to-update-the-date-of-expired-wantoffer-and-re-post-with-the-new-date).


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


# Creating an Offer

**Every member can publish offers** in the Komunitin app. An offer is a post that includes:

- **Multiple pictures** to showcase what you're offering
- **Title** - what you're offering
- **Description** - details about your offer
- **Value in community currency** - you can specify a price or leave it as "request quote"
- **Category** - offers belong to categories like "Food", "Healthcare", "Professional services", "Construction", etc. (categories vary by community)

## Key Points:

- **Duration**: Offers typically last for months or years (unlike needs which expire in a few days)
- **Location**: You can include location information with your offer
- **Community Context**: All offers belong to a single community and its associated currency

## Why Create an Offer:

According to the app's alert system, users are encouraged to create offers in these situations:
1. If you have a **negative balance** and no active offers
2. If you want to contribute to the community marketplace

The newsletter feature also highlights that creating offers is promoted to members as a "Call to Action" to drive community content creation through a "Publish a new offer" link.

## Step-by-Step UI Flow

### Step 1: Navigate to Create Offer
- From the offers list page, click a **"Create Offer"** floating action button (blue button with "add" icon)
- This takes you to the URL: `/groups/{code}/offers/new`

### Step 2: Fill in the Offer Form
The form requires the following fields (shown in order):

1. **Upload Images** (optional but encouraged)
   - The form allows uploading multiple pictures
   - Hint text: "Upload offer images hint"

2. **Category** (required)
   - Dropdown selection from community categories
   - Categories include types like "Games", "Food", "Healthcare", etc.

3. **Title** (required)
   - Text input with lightbulb icon
   - Validation: Must be provided

4. **Description** (required)
   - Text area with notes icon
   - Minimum 10 characters required
   - Auto-grows with content

5. **Price** (required)
   - Text input field
   - Displays the community currency symbol next to it

6. **Expiration Date** (required)
   - Date picker field
   - Defaults to one year from the current date

7. **Published Toggle** (only on edit, not on create)
   - Toggle between "published" and "hidden" states

### Step 3: Preview
- Click the **"Preview"** button (bottom of form)
- This navigates to the preview page: `/groups/{code}/offers/{offerCode}/preview`
- You see your offer as it will appear to others

### Step 4: Publish
- On the preview page, click the **"Publish Offer"** floating button (blue button with "publish" icon)
- This sets the offer state to "published"
- Shows a confirmation notification: "Offer published"
- Redirects to your member profile page showing your offers

## Key UI Components Used
- **Quasar Framework**: The app uses Quasar UI components (QForm, QInput, QSelect, etc.)
- **Validation**: Form validates all required fields before submission
- **Responsive Layout**: Form centered and responsive (mobile to desktop)
- **Icons**: Visual indicators (lightbulb for title, notes for description)

***

# How to Update the Date of Expired "Want"/"Offer" and Re-Post with the New Date
(this procedure is not yet confirmed)

## Overview

When you publish an offer or want, you set an expiration date for it. Once that date passes, your post automatically expires and becomes hidden from other members. However, you can easily update the expiration date and make it visible again to your community.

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
- How to create a want
- Understanding post visibility
- Notification settings