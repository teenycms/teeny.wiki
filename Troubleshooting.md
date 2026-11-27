## The site or Studio won't load

- **Pages show "Not Found"** → In **Preferences → Advanced**, untick *Clean page addresses*. Your host may not support URL rewriting.
- **"Cannot write to the data folder"** → Set the `data` and `uploads` folders to permission `755` or `775`.
- **A blank page or "500 error"** → Check your host's error log (cPanel → *Errors* or *Metrics → Errors*). Teeny also logs errors to `data/logs/error.log`, which only you can read by FTP.
- **Warnings about `session.sid_length` in the error log** → Harmless on PHP 8.4. Update to Teeny 1.0.4 or newer to silence them.

## Signing in

- **Forgot your password** → Use your rescue code or a reset email. See [Email and password recovery](Email-and-password-recovery).
- **"Too many failed attempts"** → Wait 15 minutes. If you've signed in successfully from the same browser and internet connection in the last 30 days, you can still sign in with the right password even while the username is locked. Or delete `data/throttle.json.php` by FTP.
- **Lost your phone (two-factor)** → Sign in with one of your recovery codes, or ask another owner to turn off two-factor for you under **Team**.
- **Forgot the only owner password and lost the rescue code** → By FTP, delete `data/users.json.php` and upload `install.php` again. The installer lets you create a new owner. Your pages are kept.

## Email

- **Reset emails or message alerts don't arrive** → See [Email and password recovery](Email-and-password-recovery). Messages from your contact form are always saved in **Messages** either way.

## Uploads

- **Image upload fails** → Images must be JPG, PNG, GIF or WebP and smaller than 8 MB (change this with `TEENY_MAX_UPLOAD_MB` in `config.php`). Very large dimensions (over 12,000 pixels) are refused.
- **Can't upload themes or plugins** → Your server is missing PHP zip support, or `themes/` and `plugins/` aren't writable. You can always unzip the package on your computer and copy its folder into `themes/` or `plugins/` by FTP.

## After updating

- **The Studio looks old or broken** → Do a hard refresh (Ctrl+F5 or Cmd+Shift+R).
- **Something stopped working** → Check that you uploaded every file listed in the [changelog](https://github.com/teenycms/teeny/blob/main/CHANGELOG.md), or upload the whole update zip again.

Still stuck? [Open an issue](https://github.com/teenycms/teeny/issues) with your Teeny version (bottom of any Studio page), your PHP version and what you see.
