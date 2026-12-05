# County Hunter Spotter

A one-page, mobile-friendly app for posting county hunter spots to the
[W6RK cluster](https://ch.w6rk.com/).

**Use it:** https://n9eat.github.io/ch-spotter/ — add it to your phone's home screen.

- Set your call once; pick the mobile, band and county; tap **Spot it**.
- County lines, POTA/KFF notes, recent calls and counties.
- Light, two dark themes, and red/green night modes.
- Low-bandwidth: a spot costs about 1 KB; W6RK's page loads only when you open "Check on W6RK".

Everything is in `index.html`. Your call and recent entries are stored only on your own device.

## Troubleshooting: "Not sent — something blocked it"

If the app says a spot was **not sent** while you are online, the most common cause is an
**ad blocker or privacy tool** stopping the app from sending the spot to ch.w6rk.com. Known examples:

- **uBlock Origin** (confirmed) and other blocker extensions such as AdGuard, Ghostery or Privacy Badger
- **Brave Shields**, and Firefox / Floorp **Enhanced Tracking Protection** set to *Strict*
- Network-wide blockers such as **Pi-hole** or NextDNS

**Fix:** turn the blocker off for `n9eat.github.io`, then reload the page and post again.

- *uBlock Origin:* open the page, click the uBlock Origin icon, click the large power button
  so it turns grey ("disabled on this site"), then reload.
- *Brave:* click the lion icon in the address bar and turn Shields **off** for this site.
- *Firefox / Floorp:* click the shield icon left of the address and turn
  Enhanced Tracking Protection **off** for this site.

Blockers can also stop the **Check on W6RK** panel from loading. The same fix applies.

After changing a setting, post one spot and confirm it with **Check on W6RK**, or at
[ch.w6rk.com](https://ch.w6rk.com/), before relying on it.
