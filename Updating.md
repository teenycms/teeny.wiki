Teeny has no database, so updating just means replacing files. There's no update script to run.

## The quick way

1. **Back up.** In the Studio, open the profile menu → **Vault** → **Download site copy**. Also download your images (or the `uploads/` folder by FTP).
2. **Download** `teeny-cms-x.y.z-update.zip` from the [latest release](https://github.com/teenycms/teeny/releases/latest). It contains every program file and nothing from your content.
3. **Upload and extract** it in your site folder, and let it replace the existing files.
4. **Reload** the Studio. The version at the bottom of every Studio page shows the new number.

The update zip never includes `install.php`, `data/` or `uploads/`, so it can't overwrite your pages, settings, team or images.

## Never overwrite these

| Folder or file | What's in it |
|---|---|
| `data/` | your pages, settings, team, messages and subscribers |
| `uploads/` | your images |
| `config.php` | your own settings, if you created one |

Don't delete folders before uploading. Just upload over them. Themes and plugins you added yourself stay.

## Updating file by file

Each entry in the [changelog](https://github.com/teenycms/teeny/blob/main/CHANGELOG.md) lists **which files changed**. If you prefer, upload only those.

## After updating

- Check the changelog for anything to do afterwards. For example, 1.0.3 added **Preferences → Email**, and 1.1.0 added rescue codes, which you create in **Profile & security**.
- If something looks old, do a hard refresh (Ctrl+F5 or Cmd+Shift+R). Each release changes the version number, so browsers normally load the new files on their own.

---

*"Tiny CMS. Zero database."*
