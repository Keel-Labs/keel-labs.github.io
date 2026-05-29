---
layout: ../layouts/LegalLayout.astro
title: "Privacy Policy — Keel"
description: "How Keel handles your data. Local-first, no telemetry, no data sale."
---

# Privacy Policy

**Last Updated:** May 2026

## Overview

Keel is a desktop-first application designed with privacy as a core principle. **Your data lives on your machine.** The Keel desktop app does not track you and does not sell your data.

Keel also offers an optional service called **Keel Cloud** that lets you send captures from an iPhone to your Mac and receive reminder push notifications on your phone. Keel Cloud operates as a thin transport layer: it does not store your notes, your chat history, or your brain content. The "Keel Cloud" section below explains exactly what it does store, for how long, and why.

This policy explains what data Keel collects, how it's used, and your rights.

---

## What Data Keel Collects

### Data You Create and Control

Everything you create in Keel — chat messages, captures, project context, tasks, daily logs, and wiki bases — is stored **locally on your computer** in a folder you designate (typically `~/Keel`).

- **No cloud backup by default.** Your data stays on your machine unless you explicitly choose to sync it or back it up yourself.
- **You own the files.** All data is stored in plain markdown and JSON files that you can read, edit, copy, or delete at any time.
- **Portable.** You can move your entire Keel workspace to another machine, another app, or another service.

### Configuration Data

Keel stores your settings locally, including:
- Workspace location
- Theme preference (system, dark, light)
- AI model preferences (Claude, OpenAI, etc.)
- Timezone
- Your name

Settings are stored at:
- **macOS:** `~/Library/Application Support/Keel/settings.json`
- **Windows:** `%APPDATA%/Keel/settings.json`
- **Linux:** `$XDG_CONFIG_HOME/keel/settings.json`

### API Keys

If you configure API keys for Claude, OpenAI, OpenRouter, or other providers, those keys are:
- **Stored locally** in your settings file (plaintext)
- **Never sent to Keel servers** (because there are none)
- **Only used** to make requests to the third-party provider you've chosen
- **Your responsibility to protect.** If your computer is compromised, treat your API keys as compromised.

**Recommendation:** Use restricted API keys from your providers where possible (e.g., Claude API keys with per-minute rate limits).

### Chat Sessions

Chat history is stored locally in an SQLite database:
- **Location:** `<workspace>/.config/keel.db`
- **Ownership:** You own this file
- **No automatic sync:** Unless you manually export or sync, this data stays on your machine

---

## What Data Keel Sends

### To AI Providers

When you send a chat message, Keel sends:
- Your message
- Relevant context assembled from your workspace (project notes, tasks, recent captures)
- System prompt customized for your situation

**To which providers?** Whichever you've configured in settings.

**Example providers and their policies:**
- **Claude (Anthropic):** See [Anthropic's Privacy Policy](https://www.anthropic.com/privacy)
- **OpenAI:** See [OpenAI's Privacy Policy](https://openai.com/privacy/)
- **OpenRouter:** See [OpenRouter's Privacy Policy](https://openrouter.ai/privacy)
- **Ollama:** Local model; no data sent elsewhere

### To Google Services (Optional)

If you connect your Google account:
- **Google Calendar:** Keel reads upcoming events to include in daily briefs. No events are modified or sent anywhere except your calendar.
- **Google Docs:** Keel can read docs you share and export Keel's outputs to Google Docs. This uses OAuth 2.0; you can revoke access anytime in your Google account settings.

**No permanent sync:** Keel reads Google services on-demand. Events and docs are fetched fresh each time and not stored in Keel's database.

### To Keel

**The Keel desktop app does not collect telemetry.** Your usage, settings, and chat history are never sent to Keel servers. If you use the optional Keel Cloud service (described below), a limited set of data transits Keel's server, but Keel does not log the content of your captures or chat messages, and never uses any of that data for analytics or model training.

---

## Keel Cloud (Optional)

Keel Cloud is an optional service that some users enable to:
- Send captures from an iPhone to their Mac
- Receive reminder push notifications on their phone when their Mac is asleep or away

You can use Keel without ever creating a Keel Cloud account. The Keel Cloud server lives at `api.keel-labs.org`, runs on Fly.io, and uses Supabase for authentication.

### What Keel Cloud collects

If you sign in to Keel Cloud, the following is stored on Keel's servers:

| Data | Purpose | Retention |
|---|---|---|
| Email address | Account identity, magic-link sign-in | Until you delete your account |
| Supabase-issued user ID | Account identity | Until you delete your account |
| Captures awaiting delivery (text + source) | Hand-off buffer between phone and Mac | **Deleted 24 hours after your Mac pulls them.** Unclaimed captures are kept until claimed or you delete your account. |
| Reminders awaiting fire (text + fire time) | Lets the server send a push notification when a reminder comes due even if your Mac is asleep | **Deleted 30 days after the reminder fires.** Unfired reminders are kept until they fire or you delete them. |
| Push notification token (APNs) | Lets the server deliver reminder pushes to your specific phone | Until your device unregisters (e.g., uninstall, sign-out) or you delete your account |
| Device label (e.g. "Medha's iPhone") | Cosmetic — shown in desktop notifications so you know which device sent a capture | Same as the capture / device row it's attached to |
| Per-user-per-day capture counts (no content, no times within the day) | Abuse detection and informing future pricing decisions | 90 days |

### What Keel Cloud does NOT collect

- **The text of your chat messages with Keel.** Chat runs entirely on your Mac against your chosen AI provider; Keel Cloud is never involved.
- **The text of your workspace files** (project notes, daily logs, wiki entries). These never leave your Mac.
- **Analytics, page views, click tracking, or usage telemetry** of any kind.
- **The content of captures or reminders is not logged** by the server (it sits in the database row, not in request logs).

### Push notifications

If you grant the iOS app permission to send notifications, your iPhone registers an Apple Push Notification service (APNs) device token with Keel Cloud. When a reminder comes due:

1. The Keel Cloud server calls Apple's APNs service with your token, the reminder title, and the reminder body.
2. APNs delivers the push to your phone.
3. Keel Cloud never sees what you tap on after that.

We send pushes directly to Apple's APNs, not through any third-party push relay. If a token comes back rejected (you uninstalled the app, the token rotated), the server soft-deletes it.

### How to delete your Keel Cloud account

You can delete your account at any time:

- **In the iOS app:** Settings → Delete Account.
- **From the web:** visit [keel-labs.org/account/delete](/account/delete) for instructions.

Deletion is immediate and removes:
- Your user record
- All captures awaiting delivery
- All reminders (fired and pending)
- All registered devices and push tokens
- Any in-flight magic-link sign-in attempts for your email

Captures already pulled to your Mac are unaffected — those live only on your Mac, under your control.

### Sub-processors

Keel Cloud relies on the following third-party services:

| Service | What they handle | Their privacy policy |
|---|---|---|
| Fly.io | Hosts the Keel Cloud API server | [Fly.io Privacy](https://fly.io/legal/privacy-policy/) |
| Supabase | Authentication (magic-link sign-in), Postgres database hosting | [Supabase Privacy](https://supabase.com/privacy) |
| Resend | Sends magic-link sign-in emails | [Resend Privacy](https://resend.com/legal/privacy-policy) |
| Apple APNs | Delivers reminder push notifications to your iPhone | [Apple Privacy](https://www.apple.com/legal/privacy/) |

---

## How Your Data Is Used

- **To power chat:** Your messages and workspace context are assembled into a prompt and sent to your chosen AI provider.
- **To improve your experience:** Keel indexes your markdown files for full-text and semantic search so chat has relevant context.
- **To help you stay organized:** Auto-capture extracts decisions and tasks from chat and writes them back to your workspace.
- **To notify you:** Reminders and daily briefs run locally on your machine.

**Your data is not used for:**
- Training AI models (unless you've shared it with an AI provider in a separate agreement)
- Building profiles or marketing segments
- Selling or trading with third parties
- Analytics or usage tracking

---

## Data Retention

You decide when data is deleted.

- **Chat sessions:** Delete from the app's session list, or delete the database file (`<workspace>/.config/keel.db`).
- **Captured notes:** Edit or delete files in your workspace folder.
- **Workspace files:** Delete the entire `~/Keel` folder to remove all data.
- **Keel Cloud account (if you have one):** Settings → Delete Account in the iOS app, or visit [keel-labs.org/account/delete](/account/delete). See the Keel Cloud section above for what gets deleted and the server-side retention windows that apply while your account exists.

If you have never signed in to Keel Cloud, there is no Keel account to delete and deleting your workspace folder is sufficient.

---

## Your Rights

### Access
You have complete access to your data. All files are plain text or JSON; you can read them in any editor.

### Portability
You can export, copy, or move your entire workspace at any time. Keel does not lock you in.

### Deletion
Delete any file or the entire workspace whenever you want. There's no "recovery" process — Keel respects your deletion.

### Correction
Edit any file directly. Keel reads and writes markdown; you're in control.

---

## Third-Party Services

Keel integrates with:

| Service | Data Shared | Their Privacy Policy |
|---------|-------------|----------------------|
| Claude / Anthropic | Chat messages + context | [Anthropic Privacy](https://www.anthropic.com/privacy) |
| OpenAI | Chat messages + context | [OpenAI Privacy](https://openai.com/privacy/) |
| OpenRouter | Chat messages + context | [OpenRouter Privacy](https://openrouter.ai/privacy) |
| Ollama | None (local only) | N/A |
| Google Calendar | Event calendar reads | [Google Privacy](https://policies.google.com/privacy) |
| Google Docs | Document reads & exports | [Google Privacy](https://policies.google.com/privacy) |
| Fider | Feedback posts you submit | [Fider Privacy](https://docs.fider.io/privacy) |

---

## Security

### On Your Machine
- Keel stores settings and data in files readable by your user account (standard file permissions).
- **No encryption at rest** (files are plaintext). This is intentional — it keeps your data portable and readable.
- If your computer is compromised, treat your API keys and chat history as compromised.

### In Transit
- Requests to AI providers and Google services use HTTPS.
- Requests to Keel Cloud (if you use it) use HTTPS, authenticated with a short-lived bearer token issued by Supabase.

### Recommendations
- Use a password-protected user account on your machine.
- Keep your operating system and dependencies updated.
- Use strong, unique API keys from your AI providers.
- Back up your workspace folder regularly (to an external drive, cloud storage you trust, etc.).

---

## Changes to This Policy

Keel is in beta. As features change, this policy may be updated. You'll be notified of material changes.

---

## Contact

Questions about this policy or your privacy? Reach out:

- **GitHub Issues:** [Keel repository](https://github.com/Keel-Labs/keel/issues)
- **Feedback Board:** [Keel Fider](https://keel.fider.io)
- **Email:** medhaforcebewithyou@gmail.com

---

## Summary

**The short version:** Your data is yours. It lives on your computer in files you own. The Keel desktop app doesn't track you and doesn't sell your data. When you talk to an AI provider, that provider sees your message and context — check their privacy policies. If you opt in to Keel Cloud, a small set of data (captures awaiting delivery, reminders, your push token, your email) transits and is held briefly on Keel's server with the retention windows listed above; chat history and workspace content never do. You can delete your Cloud account and all its data at any time. You can delete everything else anytime.
