# Connect n8n to Google Sheets with a service account

A service account is a robot Google user that n8n signs in as. It needs no OAuth redirect URL (good for `localhost`), never expires, and only sees the sheets you share with it.

## 1. Google Cloud project (5 min)

1. Open https://console.cloud.google.com → project picker → **New project** → name `bett-automation-n8n` → Create, then select it.
2. **APIs & Services → Library** → enable **Google Sheets API** and **Google Drive API**.

## 2. Service account + key

1. **IAM & Admin → Service Accounts → Create service account**.
   - Name: `n8n-sheets` → Create and continue.
   - Role: skip (no project role needed) → Done.
2. Open the new account → **Keys → Add key → Create new key → JSON** → Create. A `.json` file downloads.
3. Copy the account's email, e.g. `n8n-sheets@bett-automation-n8n.iam.gserviceaccount.com`.

> The JSON key works like a password. Never paste it into chat, a sheet or GitHub. Keep it outside your project folders.
> If key creation is blocked ("disableServiceAccountKeyCreation"), the account belongs to an organisation with that policy; use a personal Google account project instead.

## 3. Share each sheet with the service account

Open the sheet → **Share** → paste the service-account email → **Editor** → untick "Notify people" → Share.
The service account sees **only** sheets shared with it. A "The caller does not have permission" error almost always means this step was missed.

## 4. Credential in n8n

1. **Credentials → Add credential → Google Service Account API**. Name it exactly `Google Service Account - Bett`.
2. **Service Account Email:** `client_email` from the JSON.
3. **Private Key:** `private_key` from the JSON, from `-----BEGIN PRIVATE KEY-----` to `-----END PRIVATE KEY-----`. If it shows `\n` in the JSON, n8n accepts it as is.
4. Leave "Impersonate a user" off and "Set up for use in HTTP Request node" off → **Save**. n8n tests the connection.

## 5. Use it

The Google Sheets nodes in this repo already use **Authentication: Service Account** and the credential name above. For other workflows: open a Google Sheets node → Authentication → **Service Account** → pick the credential.

**Limit:** the *Google Sheets Trigger* node needs OAuth, not a service account. For triggers, use a Schedule Trigger that reads new rows, or keep OAuth for that one node.
