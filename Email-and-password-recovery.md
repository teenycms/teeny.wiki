Teeny sends two kinds of email: **password reset links** and **new message alerts**. This page explains how to make them arrive, and how to get back in if they don't.

## Ways back in if you forget your password

1. **Your rescue code** (works without email). After installing, Teeny shows a rescue code. On the sign-in page, click **Forgot password? → Use your rescue code**, enter your username or email, the code and a new password. You get a new code straight away, because each code works once. You can make a new code any time in **Profile & security → Rescue code**.
2. **A reset email.** Click **Forgot password?**, enter your username or email, and open the link within one hour.
3. **Another owner** can set a new password for you under **Team**.
4. **Last resort:** by FTP, delete `data/users.json.php` and upload `install.php` again. The installer lets you create a new owner. Your pages and settings are kept.

## Setting up email

Open **Preferences → Email**. The checklist at the top shows what's missing:

- your website address is set
- your account has an email address
- how emails are sent

Then click **Save & send test email**. If it fails, you'll see the reason right away. **Recent emails** lists the last few emails as sent, failed (with the reason) or not sent.

### Use SMTP

Many hosts block their built-in PHP mail or send it to spam, and Gmail often rejects it. **SMTP** sends through a real mailbox and is much more reliable. New sites start with SMTP selected.

| Your email is with | SMTP server | Port / security | Password |
|---|---|---|---|
| Google Workspace or Gmail | `smtp.gmail.com` | 587 / TLS | an **app password** (see below) |
| Zoho Mail | `smtp.zoho.com` | 465 / SSL | your password, or an app-specific password |
| Your host (cPanel mailbox) | usually `mail.yourdomain.com` | 465 / SSL | that mailbox's password (see **Email Accounts → Connect Devices**) |

Set **Username** and **From address** to the same mailbox.

### Google Workspace and Gmail app passwords

Google won't accept your normal password for SMTP. You need an app password:

1. Sign in to the account that will send the emails.
2. Turn on **2-Step Verification** (Google Account → Security and sign-in).
3. Open **https://myaccount.google.com/apppasswords**. It isn't in the menu, so use this link or search for "app passwords".
4. Create one called "Teeny" and paste the 16 characters (without spaces) into Teeny's **Password** box.

If the page says the setting isn't available, a Workspace admin must allow 2-Step Verification under **admin.google.com → Security → Authentication**.

## When the test says "Sent" but nothing arrives

"Sent" means your server accepted the email. If it never shows up:

- **Check spam and Promotions.**
- **Your email is hosted elsewhere** (Google Workspace, Microsoft 365, Zoho) but the site is on cPanel: set **cPanel → Email Routing** to **Remote Mail Exchanger**, otherwise the host keeps mail for your domain on the web server.
- **Your domain can't prove it may send mail.** Using SMTP through your real mailbox fixes this. If you send through your host instead, make sure SPF and DKIM are valid (cPanel → **Email Deliverability**; if your DNS is on Cloudflare, copy the records there by hand).
- cPanel's **Track Delivery** shows the receiving server's reply, which usually names the exact problem.

## "Could not connect"

Your host may block outgoing mail connections. Try the other port (465 with SSL, or 587 with TLS), or ask your host to allow outgoing SMTP to your mail server.
