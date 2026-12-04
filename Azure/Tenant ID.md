# Microsoft Entra ID — Multi-Tenant Login Notes & App Guide

This project helps you test and understand how **Tenant ID**, **Client ID**, **Redirect URI**, and **Multi-Tenant Login** work with Microsoft Entra ID (Azure AD).

---

## 1. Key Concepts

### Client ID (`Application (client) ID`)
- Azure gives you this ID after you create an **App Registration**.
- It identifies **your application** (not the user).
- **Without a Client ID, the app cannot log in.** Without it, Microsoft does not know:
  - Which app is asking for login
  - Which URL is safe to send the user back to
  - Which users or tenants are allowed to sign in
  - What permissions (`name`, `email`, etc.) the app is asking for

### User Tenant ID (`tid`) & Object ID (`oid`)
- **Tenant ID (`tid`)**: The unique ID of the Azure directory (organization) that a user belongs to.
- **Object ID (`oid`)**: The unique ID of each individual user inside that tenant.

```text
           Admin (Tenant A)
                  |
        ---------------------
        |                   |
      userA               userB
```

- `Admin`, `userA`, and `userB` all have the **same Tenant ID** because they belong to the same Azure organization.
- Each of them has their **own unique Object ID** inside that Tenant ID.
- If someone logs in from a different Azure account (Tenant B), they will have a **different Tenant ID**.

---

## 2. How Login Works Step by Step

1. User opens `http://localhost:3000` and clicks **Sign in with Microsoft**.
2. Your app sends the user to Microsoft with its **Client ID**:
   > *"Hi Microsoft, I am app `4365610c-...`. Please sign this user in and send them back to `http://localhost:3000`."*
3. Microsoft looks up that **Client ID** in Azure and checks 3 things before showing the login screen:
   - Does this app exist?
   - Is `http://localhost:3000` on the approved **Redirect URI** list for this app?
   - Is this user's account type allowed? (Your tenant, another Azure tenant, or personal account)
4. After the user logs in, Microsoft issues and signs an **ID Token** and sends it back to your app:
   - `tid` = the user's Tenant ID
   - `iss` = `https://login.microsoftonline.com/<user-tenant-id>/v2.0` (which tenant issued the token)
   - `aud` = your **Client ID** (proves this token was made for your app)

---

## 3. Why Redirect URI Is Important

- A **Redirect URI** is the exact URL where Microsoft sends the user back after login.
- **What happens without Redirect URI protection:**
  Your Client ID is public. If Microsoft did not check the Redirect URI, an attacker could copy your Client ID into their own fake website, trick users into logging in, and steal their tokens/data.
- Because Redirect URI is checked strictly, Microsoft only sends login responses to URLs you approved in Azure Portal (like `http://localhost:3000` in dev, or `https://yourapp.com` in production).

---

## 4. How to Allow Personal Microsoft Accounts (like `@gmail.com`)

- Personal Microsoft accounts require **v2.0 tokens**.
- If Azure shows an error when enabling personal accounts (`requestedAccessTokenVersion is invalid`):
  1. Open your App Registration in **Azure Portal**.
  2. Click **Manifest** on the left menu.
  3. Set:
     ```json
     "signInAudience": "AzureADandPersonalMicrosoftAccount",
     "api": {
       "requestedAccessTokenVersion": 2
     }
     ```
     *(If your manifest uses `accessTokenAcceptedVersion`, set that to `2`.)*
  4. Click **Save**.
- In the web app, select **Authority Mode = `common`**.

---

## 5. How to Allow Only Your Organization + Selected Other Organizations

Azure App Registrations only give 3 broad choices:
- **1 tenant only** (Single-tenant)
- **All Entra ID organizations** (Multi-tenant / `organizations`)
- **All organizations + personal accounts** (`common`)

Azure does not have a single checkbox to pick *"only Organization A + Organization B + Organization C"*. Instead, real apps handle this in one of two ways:

### Option 1: Multi-Tenant App + Tenant ID Allowlist *(Most Common for SaaS / B2B)*
1. **In Azure Portal (App Registration):**
   - Set **Supported account types** to **Multitenant (Any Microsoft Entra ID tenant)** without personal accounts.
   - In the app, set **Authority Mode** to `organizations`.
2. **In Your App (Backend / Database):**
   - Keep a list of approved **Tenant IDs** (for example: Your Org `tid`, Client 1 `tid`, Client 2 `tid`).
   - After Microsoft returns the token, read the `tid` claim:
     - If `tid` is in your allowed list -> allow access.
     - If `tid` is not in your allowed list -> block access (*"Your organization is not authorized"*) and sign them out.
3. **Important Security Rule:**
   - Always verify the token signature and `tid` on your **backend server** (`Node.js` / API), not only in browser JavaScript.

### Option 2: Single-Tenant App + B2B Guest Users + Assignment Required *(No-Code Azure Control)*
1. Keep your App Registration as **Single-tenant** (your organization only).
2. In **Azure Portal -> Microsoft Entra ID -> Enterprise applications -> your app -> Properties**, set **Assignment required? = Yes**.
3. Invite specific users from the other organizations into your Azure tenant as **Guest users (B2B)** and assign them to the app.
- **Tradeoff:** You have to invite and manage those external users inside your own tenant instead of letting each organization manage their own users.

---

## 6. How to Run This App

1. Install dependencies and start the server:
   ```powershell
   npm install
   npm start
   ```
2. Open `http://localhost:3000` in your browser.
3. Enter your **Application (Client) ID** (and optionally **Your Home Tenant ID**), choose your **Authority Mode**, and click **Save Settings**.
4. Sign in with your own Azure account, then use **Switch Account** to log in with a different Azure account and compare the `tid` and `iss` values.
