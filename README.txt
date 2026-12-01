AGRO SHOP MANAGER - installable offline app
===========================================

STEP 1: Put this folder online once (free, takes about 2 minutes)
-----------------------------------------------------------------
The app must be served over https to be installable. Pick one:

  A) Netlify Drop (easiest, no account needed to start)
     1. Unzip this file.
     2. Open https://app.netlify.com/drop
     3. Drag the whole unzipped folder onto the page.
     4. Netlify gives you a link like https://something.netlify.app
        Create a free account to keep the link permanently.

  B) Cloudflare Pages or GitHub Pages
     Upload the folder contents as a new static site. No build step is needed.

STEP 2: Install it on each device
---------------------------------
  Android (Chrome):  open the link, menu (three dots) > Install app.
  iPhone/iPad (Safari): open the link, Share button > Add to Home Screen.
  Windows/Mac/Chromebook (Chrome or Edge): open the link, click the Install
     icon at the right end of the address bar.

After the first open the app works with no internet.

IMPORTANT: where your data lives
--------------------------------
- Data is stored on the device you use. Each device has its own separate
  record. Two phones will NOT show the same stock.
- Use ONE device (for example the counter tablet) for entering sales, or
  move data between devices with Shop settings > Download backup and
  Restore from backup.
- Download a backup every week or so. Clearing the browser's site data or
  uninstalling the app deletes the data on that device.
- The first time you open the app it contains sample products and bills.
  Remove them in Shop settings (or the banner on the dashboard).

UPDATING THE APP
----------------
When you replace index.html with a newer version, also change the CACHE name
at the top of sw.js (for example agro-shop-v2) so devices fetch the update.
