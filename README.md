# Clipyard

*speed gif*

A free video editor that runs entirely in the browser: import videos, photos, GIFs and sounds, edit on a multi-track timeline, export an MP4. Projects are saved in the browser.

Visitors type a password once, then land in one shared project that everyone edits live, with each other's cursors. Browsers connect directly to each other (WebRTC, introduced through public Nostr relays by Trystero), so there is no server to run. Edits and files sync while people are on the page at the same time. Private projects stay on the device.

The password is a door for friends, not strong security: the page is public and the check runs in the browser.

It is a static site with no build step. Open `index.html`, or serve the folder:

    python3 -m http.server 8000

To put it online with GitHub Pages: Settings → Pages → Deploy from a branch → pick the branch and `/ (root)`.

`lib/` holds mp4-muxer 5.1.3, mp4box 0.5.3 and Trystero 0.27.0; `fonts/` holds the title fonts. Licences are beside them.
