# HINGANEXUS — Google Apps Script Email Relay Setup

This guide connects the website to your Gmail (hinganexus@gmail.com) using Google
Apps Script. Once done, every contact message and partnership application is
emailed to hinganexus@gmail.com automatically — within seconds of submission.

## How it works

1. A visitor submits the Contact or Become-a-Partner form.
2. The submission is saved to the database AND queued in the `email_queue` table.
3. Every 30 seconds, an automatic scheduled job (pg_cron) triggers the
   `email-dispatcher` serverless function.
4. That function forwards each queued message to your Apps Script relay.
5. The relay emails it to hinganexus@gmail.com through Gmail.

## Step-by-step

1. Go to https://script.google.com while signed in as hinganexus@gmail.com.
2. Click **New project**, name it "HINGANEXUS Email Relay".
3. Delete the sample code, paste the code below, and save.

```javascript
// HINGANEXUS email relay
// Receives JSON: { type, subject, html, to }
// Emails it to the company Gmail account (or a chosen recipient for replies
// and status confirmations).

function doPost(e) {
  try {
    const body = JSON.parse(e.postData.contents);
    if (!body || !body.subject || !body.html) {
      return jsonResponse({ ok: false, error: 'Missing subject or html' });
    }
    const to = body.to && String(body.to).indexOf('@') > 0
      ? String(body.to)
      : 'hinganexus@gmail.com';
    MailApp.sendEmail({
      to: to,
      subject: String(body.subject).slice(0, 200),
      htmlBody: String(body.html),
      name: 'HINGANEXUS Website',
    });
    return jsonResponse({ ok: true });
  } catch (err) {
    return jsonResponse({ ok: false, error: String(err) });
  }
}

function jsonResponse(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Click **Deploy → New deployment**.
5. Click the gear icon next to "Select type" and choose **Web app**.
6. Set:
   - Description: `HINGANEXUS email relay`
   - Execute as: **Me**
   - Who has access: **Anyone**
7. Click **Deploy**. Approve the permissions prompt (choose your account,
   "Advanced → Go to … (unsafe)" — this is your own script — then Allow).
8. Copy the **Web app URL** it shows (looks like
   `https://script.google.com/macros/s/AKfycb…/exec`).

## Connect it to the website

The email-dispatcher serverless function reads the relay URL and its secret from
the project's server-side secrets (`APPS_SCRIPT_URL` and `APPS_SCRIPT_TOKEN`).
Send both to the HINGANEXUS developer (or add them in the Bolt project's secret
settings), and the relay goes live.

## What gets emailed

- **Contact form** → subject "New contact message", body with the visitor's name,
  email, phone and message, plus a direct reply address.
- **Partnership application** → subject "New partnership application", body with
  the organization's details and a link to download the application document
  from the admin dashboard.
- **BazaAgronome message alerts** → farmers and agronomists receive a short
  email telling them a new message is waiting; they log in to their dashboard to
  read and reply. Only the first unread message triggers an email, and the email
  is written in the recipient's language.

Partnership documents are NOT emailed — they are stored securely and appear
  in the admin dashboard; the email notes the document name so admins know to
  download it there. Gmail attachments are not sent through the relay.
- To change the destination inbox later, edit the `to:` fallback in the script
  and create a new deployment version.
