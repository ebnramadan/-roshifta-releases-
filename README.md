# Roshifta downloads

Current preview: **0.36.0** — Create Master Product List with live progress, compact entry-header icons, iOS Home Screen metadata and loading feedback. [Windows installer](https://github.com/ebnramadan/-roshifta-releases-/releases/latest/download/RoshiftaSetup.exe) · [Release notes and ZIP](https://github.com/ebnramadan/-roshifta-releases-/releases/tag/desktop-v0.36.0).

Existing Master Product List creation jobs resume. Creation shows counts, progress, last update, an approximate remaining-time estimate when available and explicit completion. Matching starts after the initial list finishes. Use the saved permanent link in Safari, then Share → Add to Home Screen; sign-in may be required in standalone mode. The outer header uses compact refresh/account icons and retains language selection in the embedded app.

For the retired-link message, update all PCs and use Connection setup → Repair network connection. Your local stock and receipts remain. Open Pharmacies to manage the single network directly. Network settings lets you change its name or delete it after finishing pending transfers and seeding. Deletion clears the central network, retaining local records, server pairings and analytics; a replacement requires a fresh seed and matching.

Open Settings → Connections. **Server** is available on Windows 7 SP1 and newer; **Tailscale is Coming soon**, recommended for Windows 10/11. The future group-wide transport switch retains the same server, shared product IDs and database; Tailscale still requires a host PC.

On the designated host, create a fresh Server account, verify email and sign in. Choose Host on this PC, set and confirm a server owner password, then start. Save the permanent phone link and connect this pharmacy. Other pharmacy PCs use the same Server account and a five-minute pairing code. The server password is separate from the account password and local staff passwords.

The host stores shared catalogue, verified source links, prices, expiry-aware transfers, notifications and analytics in SQLite. Pharmacy applications reconcile operational changes every 60 seconds while running; analytics upload every 30 minutes. Sync now forces pending work. Local work continues offline. The independent host service continues when checkout closes and starts at Windows sign-in. Hourly central recovery copies retain the latest 48; automated host migration is not included.

Plink opens an outbound SSH tunnel through localhost.run, without router port forwarding. Its free address may change. The permanent account page now embeds the verified current server, retaining the browser address and offering Refresh connection. Update the host first. Embedded login works without third-party cookies; changing the frame address or reloading may require the server password again. The fresh Firebase project handles account authentication and a small owner-private Server ID/address directory only. It does not store pharmacy reports or branch records. Healthy cached endpoints need no directory lookup. An offline host cannot be made reachable by the directory.

The entire old Firebase project was deleted at the owner's request. Old cloud users, configuration and branch services are retired. Create a fresh Server account. If setup reports an old network relationship, explicitly reset that retired link and create or join the server group. Local stock, receipts and product identities are retained. **Do not re-import existing stock.** Seed the master once, then use resumable matching for joining pharmacies.

Windows installer and server/browser workflows passed. The released 0.35.0 updater downloaded and verified signed 0.36.0. Real Windows 7 hardware, multi-PC/offline and relay-change pilots remain required. GitHub only; existing Drive files are unchanged.

Back up, save your work and Exit Roshifta before manual installation. Install over the existing copy; do not reset the pharmacy. The installer selects its modern/legacy runtime. Publisher signing is omitted by owner choice, so Windows policies may block installation.

The update manifest is RSA/SHA-256 signed; the app verifies installer hash and size. The private signing key is never included. This repository contains release binaries and metadata only; application source and pharmacy records are private. Use Settings → App updates → Check for updates to download and install. Versions 0.16.0 and older require a one-time manual installation of a newer version.
