### Is Teeny free?

Yes. It's free and open source under the [Apache License 2.0](https://github.com/teenycms/teeny/blob/main/LICENSE). Use it for your own sites and for client work. If you share a modified version, it must use its own name and logo (see [NOTICE](https://github.com/teenycms/teeny/blob/main/NOTICE)).

### Do I need a database?

No. Pages, settings and messages are saved as plain files in the `data/` folder, protected so visitors can't open them.

### Which hosting works?

Almost any shared host with PHP 8.1 or newer: cPanel, DirectAdmin, Plesk and others. Apache, LiteSpeed, IIS and nginx all work.

### How do I back up my site?

In the Studio, open the profile menu → **Vault** → **Download site copy**, and download your images too. Or copy the `data/` and `uploads/` folders by FTP. That's your whole site.

### Can I move my site to another host?

Yes. Copy the whole folder (including `data/` and `uploads/`) to the new host. Then update **Preferences → Search engines → Website address**, and enter your SMTP password again in **Preferences → Email** (it's never included in backups).

### Can I keep my site in Git?

Yes. Your whole site is plain files, so you can commit the Teeny folder, including `data/` and `uploads/`, to see every change and roll back if you need to. Use a **private** repository only: `data/` holds password hashes, two-factor secrets, contact messages and subscriber emails. Teeny's own `.gitignore` leaves those folders out, so remove those lines in your site's copy if you want them tracked. Inside the Studio, every page also keeps its last 20 versions under **Version history**.

### Can more than one person edit?

Yes. Add people under **Team** as **Owners** (everything) or **Editors** (write pages and manage images, but can't delete pages, change settings, manage the team or install anything).

### Does Teeny track visitors?

Only if you leave visitor counting on (**Preferences → Messages & statistics**). It counts visits without cookies and without storing IP addresses.

### Is it safe to install themes and plugins from other people?

Safer than most systems: plugins can't run code on your server, their styles only affect their own section, and their JavaScript runs in a sealed sandbox. New plugins start switched off so an owner can review them. Still, only install packages from people you trust.

### Can visitors search my site?

Yes, with the built-in **Site search** add-on. Open **Plugins**, switch on **Site search**, then add a **Search** section to any page (under **Add → Links**). You can also tick **Show a search icon in the site header**. Only live pages are searched; drafts and password-protected pages never appear. It's off until you switch it on.

### Can I use Google Fonts?

Yes. In **Style → Fonts from Google**, type the font's name (for example *Playfair Display*) and click **Add font**. Teeny downloads it once and saves it on your own website, so visitors never connect to Google and you don't need a cookie notice for it. Then pick it under **Heading font** or **Body font** and save your style. If your host blocks outgoing connections, Teeny tells you; ask your host to allow them.

### Can I write a blog?

Yes, with the built-in **News** add-on. Open **Plugins**, switch on **News**, then write posts under **News** in the top bar. Posts have a date, cover image, summary and category, appear at /news, and can be scheduled for a future date. Readers can follow them by RSS at /news/feed.xml.

### Can guests RSVP to my event?

Yes. Start a page from the **Event** layout, or add an **RSVP** section to any page. Replies arrive in **Messages → RSVPs** with a running total and a spreadsheet download. Set a reply-by date to close replies automatically.

### Where do I get more themes and plugins?

In your Studio: **Style → Get more themes** and **Plugins → Get more plugins**. Click **Install**. They download from teenycms.github.io and are checked like any upload. You can also download them from the [themes and plugins page](https://teenycms.github.io/extras/) and upload the .zip yourself. When a newer version is out, a notice appears at the top of the Style or Plugins page: click **Update**. Your theme colours are kept, and plugins that were on stay on. Their source is on GitHub at [teenycms/extras](https://github.com/teenycms/extras).

### Do I need a special theme for my kind of site?

No. A theme is a starting point, and you can take any of them a long way yourself:

- **Colours and fonts:** in **Style**, change the colours and pick heading and body fonts (including Google fonts).
- **Alignment:** under a page's **Layout**, set it to normal, centered, left or right.
- **Sections:** add, remove and reorder sections, a hero with a photo, a **Menu or price list**, a gallery, opening hours, a map, and more.
- **Per section:** set each section's position, width and title size.

For example, for a café you could start with **Minimal** or **Luxury**, warm up the colours, add a hero photo and a **Menu** section, and have a café site without installing anything extra. The official themes (like **Bistro**) are shortcuts that add extra polish, such as the printed-menu look, but they're never required.

### Can I edit the footer?

Yes, right on the page: open any page in the editor and click the footer at the bottom. You can change the text, add links and social media icons, move it left, center or right, or hide it on a page. New sites start with "© 2026 Your Site · Built with Teeny CMS", which you're free to change or remove.

### Where's the changelog?

[CHANGELOG.md](https://github.com/teenycms/teeny/blob/main/CHANGELOG.md) lists every release and the files to upload.

---

*"Teeny footprint. Full control."*
