# DLR Website

A responsive static website for Digital Labs and Research Technology (DLR).

## Run it
1. Extract the ZIP file.
2. Open the `dlr-website` folder.
3. Double-click `index.html` to preview it in a browser.

For local development, you can also open the folder in VS Code and use the Live Server extension.

## Files
- `index.html` — website structure and content
- `styles.css` — layout, colors, responsive styling, and animations
- `script.js` — mobile menu, active section navigation, and back-to-top behavior

## Brand settings
- Black: `#101010`
- White: `#FFFFFF`
- Gold: `#D4AF37`

## Contact links
- Call: `tel:+256742096022`
- WhatsApp: `https://wa.me/256742096022`
- Email: `mailto:daniellmabsreigns@gmail.com` (opens a new email addressed to DLR)

## Notes
This is the working front-end version. It does not yet include a server, database, CMS, or contact form submission backend. The DLR logo is in the header, footer, and browser tab icon. The orbital hero artwork is still a visual placeholder.


## Add the founder photo
In the About DLR section, select **Choose your photo** and pick an image from your device. The page previews it in the founder photo area. This static preview is local to that browser session; it does not upload the photo to a public server or save it for every visitor. To publish the photo for everyone, add it to the website files and configure hosting, or connect a backend/media storage service.


## Founder portrait
The founder portrait is included at `assets/founder-photo.webp` and is referenced directly by `index.html`. Keep this asset folder with the HTML file when deploying the site; the image will then display for all visitors.


## Email contact behavior
The main email action opens Gmail's web compose screen with the DLR recipient and subject prefilled. The visitor can write their message and press Send. A secondary link uses the device's configured email app (`mailto:`). If Gmail is not signed in, the visitor may be asked to sign in. This website does not silently send email; a visitor must review and send it.


## Logo and favicon
- `assets/logo.png` — full-size transparent logo
- `assets/logo-header.png` — header/footer version
- `favicon.ico`, `assets/favicon-16.png`, `assets/favicon-32.png`, `assets/apple-touch-icon.png` — browser tab and device icons (logo on a dark rounded tile)
- `assets/icon-192.png`, `assets/icon-512.png` — larger app icons, ready if you add a web manifest later
