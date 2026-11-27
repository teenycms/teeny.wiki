Try Teeny in your own browser before you put it on a web host. GitHub Codespaces gives you a private copy that runs online, with nothing to install. You need a GitHub account (a free one is fine).

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/teenycms/teeny?quickstart=1)

## Steps

1. **Open the link.** Click the button above (or go to <https://codespaces.new/teenycms/teeny?quickstart=1>), sign in to GitHub if asked, and click **Create codespace**.

2. **Wait about a minute.** GitHub opens VS Code in your browser and shows "Setting up your codespace" while it gets ready.

3. **Click "Trust Folder & Continue".** VS Code asks "Do you trust the authors of the files in this folder?". Teeny only starts after you click this.

4. **Teeny opens in a new browser tab** with the installer.
   - If no tab opens (your browser may block it), click **Ports** at the bottom of VS Code, then click the globe icon next to **Teeny CMS** (port 8000).
   - GitHub may show a quick sign-in step first. That's normal.

5. **Install Teeny** just like on a real host: enter a site name, choose a template and theme, and create your account. Save the rescue code it shows. Then you're in the Studio and can start editing pages.

6. **When you're done**, the Codespace stops by itself after a while without use. To delete it, go to <https://github.com/codespaces>, click **⋯** next to it and choose **Delete**. Your test site is deleted with it.

## Good to know

- **Coming back later:** open the same link again (with `?quickstart=1`). It takes you back to your existing Codespace with your test site, instead of making a new one.
- **Emails:** password reset emails won't send unless you set up SMTP in **Preferences → Email**. For a quick test, remember your password or keep the rescue code.
- **It's private and for testing only:** only you can open the address. Don't use a Codespace as a live website.
- **Free allowance:** GitHub gives free accounts a monthly allowance of Codespaces hours. A short test uses only a little of it.
- **Optional features:** the installer may show a warning for image resizing and Zip support. Both are optional, and Teeny works fine without them.

## Other ways to try it

Prefer your own computer? See [Try it without a web host](Installation#try-it-without-a-web-host) for a one-line PHP or Docker command.

Ready for a real site? Follow [Installation](Installation).
