---
layout: ../../layouts/LegalLayout.astro
title: "Delete your Keel Cloud account — Keel"
description: "How to delete your Keel Cloud account and all associated server data."
---

# Delete your Keel Cloud account

This page is for users who have signed in to **Keel Cloud** — the optional service that syncs captures from your iPhone to your Mac and delivers reminder push notifications to your phone.

If you have never signed in to Keel Cloud, there is nothing to delete on our servers. You can simply remove the Keel apps from your devices and delete your local workspace folder.

---

## Delete from inside the iOS app (recommended)

This is the fastest path. Most users should use it.

1. Open the **Keel** app on your iPhone.
2. Go to **Settings** (the gear icon).
3. Scroll to the bottom and tap **Delete Account**.
4. Confirm when prompted.

Deletion is immediate. You will be signed out of Keel Cloud on every device.

---

## Delete from the desktop app

1. Open **Keel** on your Mac.
2. Go to **Settings → Cloud**.
3. Click **Delete Account**.
4. Confirm when prompted.

---

## Don't have access to either app?

If you've uninstalled both apps but still want to delete your Keel Cloud account, email us at **support@keel-labs.org** from the email address you used to sign in to Keel Cloud. Include the phrase **"delete my account"** in the subject line.

We will:

1. Confirm your identity by sending a magic-link to that email address.
2. Once you click the link, delete your account within 7 business days.
3. Email you confirmation when the deletion is complete.

---

## What gets deleted

When you delete your Keel Cloud account, the following data is removed from our servers immediately:

- Your user record (email, Supabase-issued user ID).
- All captures awaiting delivery to your Mac.
- All reminders (both pending and previously fired).
- All registered devices and push notification tokens.
- Any in-flight magic-link sign-in attempts for your email.

After deletion, your email address is free to register a new Keel Cloud account at any time.

---

## What is NOT affected

- **Files on your Mac.** Your workspace folder (`~/Keel` or wherever you chose) is entirely local. Deleting your Cloud account does not touch it. To remove that data, delete the folder yourself.
- **Captures already delivered to your Mac.** Once a capture has been pulled from Keel Cloud to your Mac, it lives in your workspace as a normal markdown file. Server-side deletion does not reach back and remove it.
- **Local chat history.** Chat sessions are stored on your Mac in a SQLite database (`<workspace>/.config/keel.db`). They have never been on Keel Cloud and are unaffected.
- **Third-party providers** you've configured (Anthropic, OpenAI, Google). Revoke access in those services separately if you no longer want to use them.

---

## Questions

For anything else, contact **support@keel-labs.org**.

For a full description of what Keel Cloud stores and for how long, see our [Privacy Policy](/privacy).
