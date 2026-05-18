FAQ for the CES flavor for community Admins in English

[What Emails to Expect When Your Group Application is Approved](#what-emails-to-expect-when-your-group-application-is-approved).

[What are the first settings I should configure when my group is created?](#what-are-the-first-settings-i-should-configure-when-my-group-is-created).

[What does setting the Initial Credit Limit to 0 mean?](#what-does-setting-the-initial-credit-limit-to-0-mean).

[When I change a group setting (e.g. Initial Credit Limit), does it apply to existing members?](#when-i-change-a-group-setting-eg-initial-credit-limit-does-it-apply-to-existing-members).

[How to add a new user](#How-to-add-a-new-user).

[How to Enable Inter-Trading Between Exchanges](#how-to-enable-inter-trading-between-exchanges).

[Do I Need to Select an Icon When Creating a Category?](#do-i-need-to-select-an-icon-when-creating-a-category)

[Is there Default Expiry Period for Wants and Offers and can admins change it?](#is-there-default-expiry-period-for-wants-and-offers-and-can-admins-change-it)

[Can a Group Support Two Currencies at the Same Time?](#can-a-group-support-two-currencies-at-the-same-time)

[How Do I Configure My Group/Exchange as a Time Bank vs. a Mutual Credit System?](#how-do-i-configure-my-groupexchange-as-a-time-bank-vs-a-mutual-credit-system)

[If the Group Admin Changes the Currency Value, Does It Affect Trades Within the Group?](#if-the-group-admin-changes-the-currency-value-does-it-affect-trades-within-the-group)

[Who Sets the Conversion Rate Between Communities Using Different Currencies?](#who-sets-the-conversion-rate-between-communities-using-different-currencies)

[Can Members from Different Groups Trade with Each Other?](#can-members-from-different-groups-trade-with-each-other)

# What Emails to Expect When Your Group Application is Approved

(this procedure is not yet confirmed)

After a **superadmin** approves your group application in the system, you will automatically receive a **Group Activation Email** at the email address associated with your admin account. This is the official notification that your community is ready to go live. The subject of the email is "Your community [GroupName] has been activated!"


***
# What are the first settings I should configure when my group is created?
(this procedure is not yet confirmed)

- **Set up your currency**: Define currency code, name, symbol, and decimal places
- **Configure currency settings**: 
   - Set credit limits and maximum balances
   - Enable/disable transfer methods (simple send, receive, QR codes, etc.)
   - Configure account defaults
- **Set up categories**: Define what types of offers and needs members can post
- **Configure group settings**: 
   - Set contact information
   - Upload community logo/image
   - Add group description and rules
- **Invite administrators**: Add other people as administrators if needed
- **Configure notifications**: Set up email frequency and preferences
- **Onboard members**: Start inviting community members to join
- **Enable marketplace features**: Publish initial offers/needs to demonstrate features

***

# What does setting the Initial Credit Limit to 0 mean?
(this procedure is not yet confirmed)

**Setting the Initial Credit Limit to 0 means that new accounts will have no credit facility** — they cannot go into negative balance.

The **credit limit** represents the *maximum negative balance* an account can reach. It's the amount an account owner can borrow through receiving services before they must provide equivalent services in return. 

Communities that want to prevent debt and ensure members earn before spending can set this to 0.

Changing this setting does not affect existing accounts that already have credit limits assigned.

In the CES (Community Exchange System) terminology, this is about **community standing**. An initial credit limit of 0 means new members start with zero standing—they must prove their participation value first through receiving before they can give using credit. This is actually a conservative, trust-building approach in some community models.

***

# When I change a group setting (e.g. Initial Credit Limit), does it apply to existing members?
(this procedure is not yet confirmed)

**It depends on the specific setting.** Some group settings apply only to **new members**, while others apply **to all members** immediately.

## Settings That Do NOT Affect Existing Members

The following "initial" settings only apply to accounts created **after** the change:

| Setting | CES Label | Details |
|---------|-----------|---------|
| **Initial Maximum Commitment** | `initialCredit` | The maximum commitment that an account can have after signing up. **Changing this value will not affect existing accounts.** |
| **Initial Maximum Accumulation** | `initialMaximumBalance` | The maximum accumulation that an account can have after signing up. **Changing this value will not affect existing accounts.** Leave to 0 for unlimited. |

## Settings That Apply to All Members

The following settings apply to **all existing and future members**:

- **Allow external users to list community users**
- **Enable community newsletter**
- **Default newsletter frequency**
- **Minimum offers/wants requirements** (for signup)
- **Community terms and conditions**
- **External trades settings** (Komunitin protocol, Credit Commons, etc.)
- **Transfer methods and directions**

### Key Takeaway

✅ **Initial settings are "one-time"** — They only apply to accounts created after the change.  
✅ **Feature settings are global** — They apply to the entire community immediately.  
✅ **Account limits are individual** — Each user's commitment and accumulation limits are set separately and persist independently.

---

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
# How to Enable Inter-Trading Between Exchanges

(this procedure is not yet confirmed)

## Overview

CES enables trading between separate community currency exchanges through a mechanism called **trustlines**. This guide explains how to establish trustlines so your community can engage in inter-trading with other communities.

## Key Concepts

### What is a Trustline?

A trustline is a trust relationship established between two different community currencies, allowing their members to trade with each other. When your community establishes a trustline with another community:

- **You specify a limit**: This is the maximum amount (in your local currency value) that the external community can owe to your community
- **Trade becomes possible**: Members of the other community can send transfers to your members
- **Directional relationship**: Creating a trustline from A→B does not automatically allow B→A trading; both communities may need to establish reciprocal trustlines

### How External Transfers Work

External transfers work through a Conversion rate mechanism:

1. Each community sets a fixed Conversion rate for their currency against a global unit called **HOUR** (representing an average hour of labor)
2. When a transfer crosses community boundaries, both currencies are automatically converted using their respective HOUR rates
3. The **Stellar blockchain** handles the exchange, ensuring secure, transparent transactions
4. Multiple hops are possible: If communities A and C don't directly trust each other but both trust B, transfers can flow A→B→C

---

## Setup Instructions: CES Flavor

### Step 1: Access Currency Administration

1. Log in to your CES instance as a **currency administrator**
2. Navigate to **Administration** → **Currency Settings** (or the admin dashboard)
3. Look for the **"Inter-Trading Configuration"** or **"External Transfers"** section

### Step 2: Enable Inter-Trading Protocol

1. Locate **"Enable external transfers"** or **"Enable inter-trading"**
   - Toggle this **ON**
2. Configure inter-trading options:
   - **Allow external sending**: Enable if your members should be able to send to other communities
   - **Allow external receiving**: Enable if your members should receive from other communities
   - **Auto-accept external transfers**: Choose whether manual approval is required

### Step 3: Configure Trading Limits

Set up protective limits for your community's trading:

- **Total external credit limit** (or "Maximum surplus"): Cap on how much other communities can owe you in total
- **Total external maximum balance** (or "Maximum deficit"): Cap on how much your community can owe all others combined

These work together with individual trustline limits to manage risk.

### Step 4: Establish Your Conversion Rate

1. In the currency settings, locate the **exchange rate** or **HOUR value** field
2. Enter your currency's rate as a ratio (e.g., 2/1 if your currency is worth 2 HOURs)
   - This determines how your currency converts when trading with other communities
3. Save the changes

### Step 5: Add Trustlines

1. Navigate to the **"Trustlines"** or **"Trading Agreements"** section
2. Click **"Add"** or **"New Trustline"**
3. Search for or select the external community's currency
4. Enter the **trustline limit** (maximum amount that community can owe you)
   - Set a realistic limit based on expected trading volume
5. Save the trustline

### Step 6: Confirm Setup

1. Review your active trustlines in the list
2. Reach out to the other community's administrator to confirm they have (or will create) a reciprocal trustline
3. Consider doing a test transaction with a small amount

### Step 7: Ongoing Management

- **Monitor balances**: Check the current balance with each trading partner regularly
- **Rebalance if needed**: Coordinate with partner communities if balances get close to limits
- **Update rates**: Adjust your HOUR Conversion rate if market conditions warrant
- **Edit trustlines**: Modify limits or disable trustlines as your trading relationship evolves

---

## Common Configuration Scenarios

### Scenario 1: Conservative Start
If you're new to inter-trading:
- Start with small trustline limits (e.g., 5,000 units)
- Require manual approval for external transfers initially
- Monitor carefully for 1-2 weeks
- Gradually increase limits as confidence grows

### Scenario 2: Active Trading Network
If your community wants robust inter-trading:
- Enable both sending and receiving
- Set auto-accept for external transfers
- Use moderate trustline limits with multiple partner communities
- Review rates quarterly to ensure fair exchange

### Scenario 3: Selective Trading
If you only want to trade with a few trusted partners:
- Only create trustlines with known, vetted communities
- Require manual approval for all external transfers
- Set conservative limits
- Maintain close communication with trading partners

---

## Troubleshooting

### **"I created a trustline, but transfers still fail"**
- Verify the other community also created a trustline back to you (if both-way trading is needed)
- Check if your external transfer limits have been reached
- Ensure the member account has "Allow external payments" enabled in their personal settings

### **"Conversion rates seem unfair"**
- Verify both communities have appropriate HOUR rates set
- Compare the rates: if your currency's rate is too high, you'll owe too little for imports
- Coordinate with the other community to adjust rates if needed

### **"Transfers are taking a long time"**
- External transfers may take a few extra seconds due to blockchain processing
- This is normal—the system is secure by design

### **"Can't find other communities to trust"**
- Contact the CES network administrators for a list of active communities
- Reach out directly to communities you wish to trade with to propose a trading agreement
- Consider starting with communities in your geographic region

---

## Key Settings Reference

| Setting | Purpose | Default |
|---------|---------|---------|
| **Enable external transfers** | Allow inter-trading at all | OFF |
| **Allow external sending** | Let your members send out | ON (if enabled) |
| **Allow external receiving** | Let your members receive | ON (if enabled) |
| **Auto-accept external transfers** | Auto-approve transactions | OFF |
| **External credit limit** | Total amount others owe you | Based on currency settings |
| **External maximum balance** | Total you can owe others | Based on currency settings |
| **Trustline limit** | Max debt per trading partner | Set per trustline |
| **Conversion rate (HOUR)** | Currency value vs. HOUR | Must be set |

---

## Next Steps

After enabling inter-trading:

1. **Communicate**: Announce inter-trading availability to your members
2. **Educate**: Share information about external transfers with your community
3. **Network**: Establish trustlines with other communities in your network
4. **Monitor**: Track external trading volume and community feedback
5. **Iterate**: Adjust settings based on real-world experience

For more technical details, see the [Documentation](https://docs.komunitin.org).


***

# Do I Need to Select an Icon When Creating a Category?

(this procedure is not yet confirmed)

**Yes, an icon is required.** You cannot create a category without selecting an icon.

## How to Create a Category with an Icon

When you create a new category, the dialog will show two fields:

1. **Category Name** - Enter the name for your category
2. **Category Icon** - Select an icon from the icon picker

Both fields must be completed before you can save the category. The **Save** button will remain disabled (grayed out) until you've:
- Entered a category name
- Selected an icon

## Icon Selection

The app provides an icon picker to help you choose an appropriate icon for your category. Select an icon that best represents the type of items in that category (for example, a book icon for educational items, a tool icon for services, etc.).

## Tips

- Choose an icon that clearly represents your category's purpose
- This makes it easier for users to quickly identify categories when browsing offers and wants
- The icon will be displayed next to the category name throughout the app


***


# Is there Default Expiry Period for Wants and Offers and can admins change it?

(this procedure is not yet confirmed)

## Default Expiry Periods

**Yes, there are default expiry periods for both Wants (Needs) and Offers:**

- **Wants (Needs)**: Default expiry period is **7 days** from creation
- **Offers**: Members can set a custom expiry date when creating or editing an offer

## Can You Change the Expiry Date?

**Yes, you can customize the expiry date.** When creating or editing a Want or Offer, you can select a specific expiration date in the "Expiration Date" field.

For Wants specifically:
- The system automatically sets the expiry date to 7 days in the future when you create a new Want
- You can modify this date before publishing if needed

For Offers:
- You can set any expiration date that suits your needs
- Offers typically last longer than Wants

## Important Notes

- **Expired items are hidden**: Once the expiration date passes, your Want or Offer becomes hidden from the marketplace
- **You can extend your listings**: If a Want or Offer is about to expire (within 7 days or 24 hours), you'll receive notifications reminding you to extend it or review it
- **Extending posts**: You can extend the expiry date by editing the listing again

## Can Admins Change Default Settings?

**Currently, no.** Administrators cannot configure the default expiry periods in the group settings. The default 7-day expiry for Wants is built into the application and cannot be customized per group. However, members can still set custom expiration dates when creating or editing their individual listings.


***


# Can a Group Support Two Currencies at the Same Time?

(this procedure is not yet confirmed)

## Short Answer

**No, a group/exchange community can only support one currency at a time.** Each community has a one-to-one relationship with exactly one currency.

## How It Works


- **One community = One currency**: Each exchange community is directly linked to a single currency
- **Currency is set at group creation**: When you create a group, you also define its currency
- **Cannot be changed to a different currency**: The currency code cannot be changed after creation
- **All members use the same currency**: Every member in a community uses that community's currency for all their transactions

## Why One Currency Per Community?

The architecture is designed this way because:
- Members can only have **one account** in one currency per community
- All offers, wants (needs), and transfers within a community use that single currency
- If a person needs multiple accounts or currencies, they would need to join different communities

## Example Scenarios

- **Community A** uses hours (code: HOUR) as its currency
- **Community B** uses a price-based currency (code: EUR) as its currency
- A person cannot participate in Community A with both hours and price-based currencies simultaneously

## What If You Want Multiple Currencies?

If you need to support different exchange mechanisms (hour-based and price-based):

1. **Option 1**: Create separate communities, each with its own currency
2. **Option 2**: Use a single currency with a flexible value system (e.g., set the Conversion rate to handle different types of value)
3. **Option 3**: Contact your development team about future multi-currency support possibilities

## For Administrators

Administrators can **edit the currency properties** (name, symbol, decimal places, Conversion rate), but they cannot switch to a completely different currency or support multiple currencies per community.


***

# How Do I Configure My Group/Exchange as a Time Bank vs. a Mutual Credit System?

(this procedure is not yet confirmed)

## Understanding the Difference

The distinction between a **time bank** and a **mutual credit system** is primarily determined by how you configure your currency's **exchange value and account limits**, not by separate "mode" settings.

- **Time Bank**: Members exchange services based on time units (typically 1 hour = 1 unit). All work is valued equally.
- **Mutual Credit System**: Members exchange goods and services with variable pricing based on supply and demand. Values can differ per service.

## Key Configuration Settings

### 1. **Currency Value (Conversion Rate)**

The most important setting for distinguishing your system type is the **Currency Value**.

**Navigate to**: Admin Settings → Group Settings

**Setting**: "Currency Value"

This value defines your currency's Conversion rate against the global HOUR unit (representing an average hour of labor).

**Examples:**
- **Time Bank**: Set the rate to `1/1` (meaning 1 unit = 1 hour of work)
- **Mutual Credit System**: Set the rate to something like `1/10` (meaning 1 unit = 0.1 hours) or adjust based on your local currency value

### 2. **Initial Credit Limit**

Controls how much members can "owe" the system when starting out.

**Setting**: "Initial Credit" (in Account Defaults section)

- **Time Bank**: Typically set to a moderate value (e.g., 12 hours) to allow members to participate even if new
- **Mutual Credit System**: Can be adjusted based on your trust model and local currency

### 3. **Maximum Balance**

Optionally limits how much a member can accumulate.

**Setting**: "Maximum Balance" (in Account Defaults section)

- **Time Bank**: Often set to unlimited or a high value to allow members to build up credits
- **Mutual Credit System**: Can be limited to prevent hoarding or to encourage circulation

## Example Configurations

### **Time Bank Setup**

| Setting | Value | Rationale |
|---------|-------|-----------|
| Currency Code | HOUR | Standard time bank identifier |
| Currency Name | Hour | Clear labeling |
| Currency Symbol | ℏ or h | Time-related symbol |
| Currency Value | 1/1 | 1 unit = 1 hour |
| Initial Credit Limit | 12 HOUR | Members start with 12 hours of credit |
| Maximum Balance | Unlimited | No cap on accumulation |

### **Mutual Credit Setup**

| Setting | Value | Rationale |
|---------|-------|-----------|
| Currency Code | COIN or custom | Non-time-based name |
| Currency Name | Community Credits | Flexible pricing |
| Currency Symbol | ¤ or custom | Non-time symbol |
| Currency Value | 1/10 (or other) | Flexible Conversion rate |
| Initial Credit Limit | Variable | Based on trust model |
| Maximum Balance | Optional limit | Can encourage circulation |

## Payment Options (Both Systems)

For both time banks and mutual credit systems, you can configure payment workflows in the **Account Defaults** section:

- **Simple Send/Receive**: Basic peer-to-peer transfers
- **QR Code Transfers**: Fast checkout experience
- **NFC Tags**: Card-like payments
- **Multiple/Batch Payments**: Bulk transfers (useful for markets or group orders)
- **Payment Requests**: Can be auto-accepted or require confirmation

## Additional Considerations

### **For Time Banks:**
- Ensure all services are valued at 1 hour per unit
- Set automatic payment acceptance to encourage quick reciprocity
- Use clear hour-based limits and descriptions

### **For Mutual Credit Systems:**
- Allow variable pricing (members set their own rates)
- Be transparent about the Conversion rate between local currency and the HOUR reference unit
- Consider moderate credit limits based on trust levels

## Changing Configuration Over Time

All settings can be modified after creation by group administrators. However:
- Changing the currency value affects future transfers and external trading
- Existing member account balances are preserved
- Changes apply to new settings for accounts created after the change

## Need Help?

If you're unsure which model fits your community, consider:
- **Time Bank**: Best for skill-sharing and service exchanges where equality is valued
- **Mutual Credit**: Better for diverse goods/services with variable market values


***

# If the Group Admin Changes the Currency Value, Does It Affect Trades Within the Group?

(this procedure is not yet confirmed)

## Short Answer

**No, changing the currency value does NOT affect trades (transfers) within your group.** Transfers within the same community use your local currency and are not affected by the Conversion rate.

However, the currency value DOES affect transfers with other communities (external transfers) and some group account defaults.

## Understanding Currency Value

The "Currency Value" setting defines your currency's Conversion rate against the global HOUR unit (representing an average hour of labor). This rate is fixed but can be adjusted anytime by the group administrator if needed.

## Impact Within Your Group: NO CHANGE

### Internal Transfers (Same Community)
- **Status**: ✅ NOT affected
- All transfers between members in your community use your local currency directly
- The amounts and balances remain exactly as they are
- Existing transfer history is preserved
- Only the Conversion rate with the global HOUR reference unit is affected

### Example
If your group has:
- Currency value: 1/1 (1 unit = 1 hour)
- Member A has 50 units
- Member A sends 10 units to Member B

**After changing currency value to 1/2** (1 unit = 0.5 hours):
- Member A still has 40 units (unchanged)
- Member B still received 10 units (unchanged)
- The Conversion rate with other communities changes, but internal balances stay the same

## What IS Affected: External Transfers

The currency value change DOES affect:

1. **Transfers with other communities** - The Conversion rate used when members trade with people in other communities changes
2. **External trading limits** - How much your community can trade with other communities
3. **Conversion rates for cross-community payments** - When converting your currency to another community's currency

## What IS Affected: New Account Defaults

The currency value change also affects:

1. **Initial credit limits for new members** - New members joining after the change may get different starting credit limits
2. **External trading account settings** - How your community interacts with external currencies

**Existing member accounts are NOT affected** - Members who already joined keep their current credit limits and balances.

## Best Practices for Changing Currency Value

Before you change the currency value, consider:

✓ **Safe to change**: If you want to adjust the relationship between your currency and the global HOUR unit

✗ **Risky situations**: 
- Changing the rate frequently might confuse members
- External communities may rely on your Conversion rate for trading
- Always communicate changes to your community in advance

## How to Change Currency Value

**Navigate to**: Admin Settings → Group Settings → Currency Value

The rate is expressed as a fraction (numerator/denominator). For example:
- `1/1` means 1 unit = 1 hour
- `1/10` means 10 units = 1 hour
- `2/1` means 1 unit = 2 hours

## Example Scenarios

| Scenario | Currency Value Change | Effect on Internal Trades | Effect on External Trades |
|----------|----------------------|--------------------------|--------------------------|
| Time bank wants to adjust HOUR value to reflect inflation | 1/1 → 2/1 | ✅ No change | ⚠️ Conversion rate changes |
| Mutual credit system adjusts local currency value | 1/10 → 1/5 | ✅ No change | ⚠️ Conversion rate changes |
| Testing rate configuration | Any change → Another | ✅ No change | ⚠️ All external exchanges affected |

## Summary

- **Internal transfers**: Completely unaffected ✅
- **Member balances**: Remain exactly the same ✅
- **Existing accounts**: No impact ✅
- **External transfers**: Conversion rates will change ⚠️
- **New members**: May see different starting credit limits ⚠️


***

# Who Sets the Conversion Rate Between Communities Using Different Currencies?

(this procedure is not yet confirmed)

## Short Answer

**Administrators only.** Individual members cannot set the conversion rate between currencies. Each community's admin sets their currency's Conversion rate against a global HOUR unit, and these rates are then used to automatically convert between communities.

## How It Works

### Step 1: Each Admin Sets Their Currency Value

Each community administrator independently sets their currency's Conversion rate as a fraction against the global **HOUR** unit (representing an average hour of labor).

**Examples:**
- **Time Bank Community**: Sets rate to `1/1` (1 hour = 1 HOUR)
- **Price-Based Community**: Sets rate to `1/10` (1 credit = 0.1 HOUR)

**Navigate to**: Admin Settings → Group Settings → Currency Value

### Step 2: System Automatically Calculates Conversion

Once both communities have their rates set, the system **automatically calculates** the Conversion rate between them using a mathematical formula:

**Exchange Formula:**
```
Amount in Community B = Amount in Community A × (Rate A numerator ÷ Rate A denominator) × (Rate B denominator ÷ Rate B numerator)
```

**Example Conversion:**
- Community A (Hours): 1 hour = 1 HOUR (rate: 1/1)
- Community B (Credits): 1 credit = 0.1 HOUR (rate: 1/10)
- Therefore: 1 hour = 10 credits (automatic conversion)

### Step 3: Members Execute Transfers

Members can then transfer between communities at the automatically calculated rate. **Members cannot override or negotiate the rate** — it is fixed by the admin settings.

## Who Controls What

| Aspect | Hours Community Admin | Credits Community Admin | Individual Member |
|--------|----------------------|------------------------|--------------------|
| Set their currency's Conversion rate | ✅ Yes | ✅ Yes | ❌ No |
| Adjust the conversion between communities | ❌ No (automatic) | ❌ No (automatic) | ❌ No |
| Accept/reject individual transfers | — | — | ✅ Yes (if enabled) |
| Negotiate better rates for specific transfers | ❌ No | ❌ No | ❌ No |

## Key Principles

1. **Fixed Rates**: Conversion rates are fixed and automatic — no negotiation between individual members
2. **Admin-Controlled**: Only community admins can influence rates by changing their currency value
3. **Transparent**: Both communities' rates are public, so members can see what the conversion will be
4. **Non-Negotiable**: Members cannot get a better or worse rate — everyone gets the same conversion

## Example Scenario

**Community A (Time Bank):**
- Currency: HOUR
- Rate: 1/1 (1 hour = 1 HOUR)

**Community B (Mutual Credit):**
- Currency: CREDIT
- Rate: 1/5 (1 credit = 0.2 HOUR)

**Conversion Rate (Automatic):**
- 1 HOUR = 5 CREDITS
- 10 HOURS = 50 CREDITS

**Member Transfer:**
- Alice (Time Bank) sends 10 hours
- Bob (Mutual Credit) receives 50 credits
- No negotiation possible — this is the fixed rate

## What If Admins Disagree?

If the two communities' admins disagree about the Conversion rate:

- **Community A** can decide not to trust Community B and disable external transfers
- **Community B** can independently set their own rate based on their valuation
- The system will calculate the conversion automatically based on the rates they set
- Communities can establish **trustlines** to control limits and direction of trade

This gives admins control over whether to trade with other communities, but once they agree to trade, the rate is automatically calculated — no renegotiation possible.

## For More Information

- See: **Currency Value Configuration** (how admins set rates)
- See: **Trustlines and External Transfers** (how communities control trading relationships)

---

**Summary**: Conversion rates between communities are **entirely controlled by community administrators**. Individual members have no say in conversion rates — they can only accept or reject transfers at the rate their admins have established.


***

# Can Members from Different Groups Trade with Each Other?

(this procedure is not yet confirmed)

## Short Answer

**Yes, members from different groups can trade with each other** — but only if their group administrators have established a trust relationship. This is called an **external transfer** and it requires specific configuration and agreements between communities.

## How It Works

### 1. Admins Establish Trust (Trustlines)

Before members can trade across groups, the administrators must set up a **trustline** between their communities.

**What is a trustline?**
- A formal agreement between two communities to allow trading
- A limit on how much currency can be traded in each direction
- A one-directional relationship (Community A trusting Community B doesn't automatically mean Community B trusts Community A)

**Example:**
- Time Bank Community admin trusts Price-Based Community up to 1,000 units
- This means Time Bank members can trade with Price-Based members, but the relationship is one-way unless the Price-Based admin also establishes a trustline back

### 2. Currency Rates Are Used for Conversion

When trading across groups, the system uses each community's currency Conversion rate (set by admins) to automatically convert amounts.

**Example:**
- Time Bank: 1 hour = 1 HOUR
- Price Community: 1 credit = 0.1 HOUR
- Alice (Time Bank) sends 10 hours → Bob (Price Community) receives 100 credits

### 3. Members Execute Cross-Community Transfers

Members can then send and receive payments across communities using:
- **Account numbers** (entered manually)
- **QR codes** (scanned from other members)
- **Member names** (if the community has a public member list)

## Configuration Requirements

### For Each Community to Enable External Trading:

**Admin Settings Checklist:**

| Setting | Required? | What It Does |
|---------|-----------|-------------|
| **Enable external transfers** | ✅ Yes | Allows trading across communities at all |
| **Allow external sending** | ✅ Yes | Members can send to other communities |
| **Allow external receiving** | ✅ Yes | Members can receive from other communities |
| **Accept external transfers automatically** | ❌ Optional | Auto-approve payments from other communities (or require manual approval) |
| **Establish trustline with other community** | ✅ Yes | Set the trade limit with specific communities |
| **Public member list** | ❌ Optional | Let members from other communities see and search your members (or use account code/QR instead) |

### Trustline Limits

Each trustline has a **directional limit** that represents the maximum trade imbalance allowed:

- **If Community A trusts Community B by 1,000 units**, it means Community A is willing to hold up to 1,000 units of Community B's currency
- **If the limit is reached**, trading stops in that direction until the balance is rebalanced

## What Can Members Do?

### ✅ Can Do:
- Send payments to members in trusted communities
- Request payments from members in trusted communities
- See the automatic Conversion rate applied
- Use QR codes for easier cross-community transfers
- Make transfers that route through intermediate communities (path transfers)

### ❌ Cannot Do:
- Trade with communities that don't have a trustline established
- Negotiate custom Conversion rates (they're set by admins)
- See members from other communities (unless that community has a public member list)
- Create their own currency or trustlines

## Example Scenario

### Setup
- **Community A (Time Bank)**: 50 members, admin enabled external transfers, rate 1/1
- **Community B (Mutual Credit)**: 30 members, admin enabled external transfers, rate 1/10
- **Trustline**: Community A trusts Community B for 500 units

### Transfer
1. Alice (Community A) wants to send to Bob (Community B)
2. Alice enters Bob's account number or scans his QR code
3. Alice sends 50 hours from her account
4. System converts: 50 hours × (1/1) ÷ (1/10) = **500 credits**
5. Bob receives 500 credits in Community B
6. Both communities' admins and members are notified

## Advanced: Path Transfers

If your community doesn't directly trust another community, the system can **route transfers through intermediate communities** (up to 4 hops).

**Example:**
- Community A ↔ Community B (trustline exists)
- Community B ↔ Community C (trustline exists)
- Community A members can now trade with Community C, even without a direct trustline

The system automatically finds the best path and applies conversion rates at each step.

## Privacy and Member Lists

Members from other communities can contact you if:
- ✅ Your community has a **public member list** (they can search for members)
- ✅ They have your **account number** (no member list needed)
- ✅ They have your **QR code** (no member list needed)

Communities can choose to hide their member list from external users to reduce spam.

## Stopping Trading

Communities can disable external trading at any time by:
- Disabling the "Enable external transfers" setting
- Removing or modifying trustlines
- Disabling specific transfer types (sending/receiving)

## Common Questions

**Q: Can a member belong to multiple communities?**
A: Yes, but as a separate member profile in each community. Each profile has its own account and currency.

**Q: What if a transfer fails?**
A: Failed transfers are automatically reversed. Members can retry or contact the other community's admin.

**Q: Are external transfers safe?**
A: Yes — they use blockchain-verified transfers and each community controls its own limits and trust relationships.

---

**Summary**: Cross-community trading is enabled by admin agreements (trustlines), not individual member choices. Once configured, members can seamlessly trade using automatic currency conversion.

