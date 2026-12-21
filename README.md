# Masaka City Busense Farmers SACCO Website

Website for the Masaka City Busense Farmers SACCO, with an installable app, floating action buttons and an AGM announcement popup.

## Files

| File | Purpose |
|---|---|
| `index.html` | The website (all styles and scripts are inside this one file) |
| `app.html` | **The SACCO app.** Opens when the installed app is launched. Works on phones, tablets and desktop |
| `manifest.webmanifest` | App details used when someone installs the site on their phone |
| `sw.js` | Service worker that makes the site installable and keeps visited pages available offline |
| `icons/icon-192.png`, `icons/icon-512.png` | Standard app icons |
| `icons/icon-maskable-512.png` | App icon for Android's rounded and shaped icon styles |
| `icons/apple-touch-icon.png` | Home screen icon for iPhone and iPad |
| `images/` | Your existing site images, including `logo.jpg`. Keep this folder as it is |

## Folder structure on your host

```
/ (main folder of the site)
├── index.html
├── app.html
├── manifest.webmanifest
├── sw.js
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon.png
└── images/
    └── (your existing images)
```

Upload `index.html`, `app.html`, `manifest.webmanifest`, `sw.js` and the `icons` folder to the same place. The site must be served over **https** for the install feature to work.

## The app (`app.html`)

One responsive app for every screen: bottom tab bar on phones, side menu on desktop and large tablets.
- **Home:** AGM 2027 countdown (Saturday, 23rd January 2027) with Add to calendar, quick actions (call, WhatsApp, loan calculator, directions).
- **Services:** savings, loans, shares, mobile money, agent banking, stationery.
- **Loans:** calculator (up to UGX 10,000,000; 2% a month for subscribed members, 3% for non-subscribed).
- **News:** the AGM 2027 announcement plus news from your admin system, kept for offline viewing.
- **Contact:** address, hours, phones, email, Maps, Facebook and a link to the full website.
- Installing from the yellow **Install app** button adds the app to the phone or desktop, and it opens straight into `app.html`, including offline.
- To change the AGM date, edit `Date.parse("2027-01-23T00:00:00+03:00")` and the calendar link in `app.html`.

## Features added to the website

**Yellow floating buttons** (bottom right, above the WhatsApp button)
- **Follow us**: opens the SACCO Facebook page.
- **Install app**: opens the browser's install prompt on Android and desktop Chrome. On iPhone it shows the "Share → Add to Home Screen" steps. It hides itself once the app is installed.
- **Bell**: reopens the AGM announcement. A red dot shows until the popup is closed.

**AGM announcement popup**
- Opens about a second after every page load or refresh.
- Currently reads: *Join us for our Full Day AGM 2027 on Saturday, 23rd January 2027.*

**Footer credit**
- A small "Managed by victadesignz.com" link sits under the Facebook icon in the footer.

## How to edit the AGM announcement

Open `index.html` and search for `EDIT HERE`. You will find this block:

```js
var AGM={
 text:"Join us for our Full Day AGM 2027 on Saturday, 23rd January 2027.",
 date:"Saturday, 23rd January 2027",
 time:"Full day",
 venue:""
};
```

- Change the text in quotes to update the message, date or time.
- Add a venue between the quotes of `venue` to show a Venue line. While it is empty, no venue line appears.
- The popup title ("Full Day AGM 2027") is in the HTML just above, in the element with `id="agm-title"`. Update it if the event name changes.

## How to change the yellow colour or button size

Search for `.fab` in the style section of `index.html`.
- Colour: `background:#FFC72C` (button) and `color:#1B1500` (text).
- Size: `height:34px` and `font:700 12.5px` (desktop). The mobile sizes are in the `@media (max-width:560px)` line below it.

## Testing the install feature

- The install prompt only works on **https** or on `localhost`. It will not work if you just double-click `index.html`.
- Chrome on Android shows the real install prompt. Safari on iPhone always shows the manual steps, because iOS has no install prompt.
- After updating `sw.js`, change the `CACHE` name inside it (for example `busense-sacco-v2`) so visitors receive the new version.

## Notes

- The site content (news, leaders, reviews and so on) still loads from your admin system at `https://admin.mcbfsacco.org`, as before.
- The new buttons and popup do not use the admin system, so edit them directly in `index.html`.

## Publishing on GitHub Pages

1. Put `index.html`, `app.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` and the `icons` folder in the root of your repository (next to your existing `images` folder), then commit.
2. In the repository go to **Settings → Pages**, choose your branch (usually `main`) and the `/ (root)` folder, and save.
3. Open `https://YOUR-NAME.github.io/YOUR-REPO/` on your phone. GitHub Pages already uses https, so **Install app** works.
4. GitHub caches files for about 10 minutes, so give updates a little time to appear. After changing `sw.js`, edit the `CACHE` name inside it (for example `busense-sacco-v3`).
5. The `.htaccess` file is not needed on GitHub Pages.
