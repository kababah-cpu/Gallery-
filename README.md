# Gift Creations — Client Gallery & Studio Portal

A lightweight, single-file photography client gallery for Gift Creations Photography & Videography in Nakuru, Kenya.

## Run locally

Open `index.html` in a modern browser. No build step or package installation is required.

## Current workflow

1. Open the page in studio/admin mode.
2. Add session photographs with **Add Photos** (or load demo images).
3. Export a standalone client gallery HTML file.
4. Send that exported file to the client.

The client file contains the gallery images embedded in the HTML, so the client can view and download them without a server.

## Client experience improvements in Phase 1

- Photo viewer works in exported client files through delegated gallery event handling.
- Gallery thumbnails can be opened with keyboard controls as well as a pointer.
- The photo viewer exposes dialog semantics and returns keyboard focus to the selected thumbnail when closed.
- Existing visual design, service catalogue, and contact details are retained.

## Current technical limits

- This is a browser-only prototype: no database, account system, cloud storage, or server-side booking workflow.
- Uploaded images are held in browser memory until the standalone gallery is exported.
- Exported HTML files embed the selected images and can become large.
- The repository is public. **Do not commit real client photographs, exported galleries containing client photos, or other private client information here.**

## Phased roadmap

- **Phase 1 — Client experience:** improve viewing, accessibility, downloads, and clarity while preserving the current design.
- **Phase 2 — Studio workflow:** improve gallery setup and owner-side management.
- **Phase 3 — Platform foundation:** evaluate secure client access, authentication, persistent storage, and booking management before introducing a backend.

## Contact

Gift Creations Photography & Videography  
Nakuru, Kenya  
WhatsApp / Phone: 0783 242 522  
Email: giftcreations254@gmail.com
