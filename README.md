# Clipyard

*speed gif*

A free video editor that runs entirely in the browser: import videos, photos, GIFs and sounds, edit on a multi-track timeline, export an MP4. Nothing is uploaded; projects are saved in the browser.

It is a static site with no build step. Open `index.html`, or serve the folder:

    python3 -m http.server 8000

To put it online with GitHub Pages: Settings → Pages → Deploy from a branch → pick the branch and `/ (root)`.

`lib/` holds mp4-muxer 5.1.3 and mp4box 0.5.3; `fonts/` holds the title fonts. Licences are beside them.
