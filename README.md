# Sharma Uniform — Factory Website

A single-page professional website for **Sharma Uniform** factory (Rewari, Haryana). Visitors can review your work, open the factory location in Google Maps, and contact you by email and phone.

## What’s included

- **Hero** — Brand name, tagline, and call-to-action buttons  
- **Our Work** — Gallery section (School, Corporate, Industrial uniforms) — add your own photos later  
- **Find Us** — Embedded Google Map and link to open in Google Maps / get directions  
- **Contact** — Email and phone cards (replace with your real email and number)  
- **Responsive** — Works on mobile and desktop  

## How to run locally

1. Open the folder `sharma-uniform` in your computer.  
2. Double-click `index.html` to open it in your browser, **or**  
3. Use a simple local server, e.g.:
   - **VS Code**: Install “Live Server” and right-click `index.html` → “Open with Live Server”
   - **Node**: `npx serve .` in the `sharma-uniform` folder  

## Customise your details

Edit `index.html` and update:

1. **Email**  
   - Find: `contact@sharmauniform.com`  
   - Replace with your real email in both the visible text and the `href="mailto:..."` link.

2. **Phone**  
   - Find: `+91 98765 43210`  
   - Replace with your real number in both the visible text and the `href="tel:..."` link.

3. **Gallery**  
   - The “Our Work” section uses placeholder blocks. To use real photos:
     - Add image files (e.g. in an `images` folder).
     - Replace each `<div class="gallery-placeholder ...">` with an `<img src="images/your-photo.jpg" alt="Description">` inside the same container, or swap the placeholder div for an `<img>` and style it in `styles.css`.

## Map link

The map is set to **Sharma Uniform** at the coordinates from your Google Maps link (Rewari area). The “Open in Google Maps” link points to the same place so users can get directions. No API key is required for this embed.

## Hosting

You can upload the contents of the `sharma-uniform` folder to any static hosting (e.g. GitHub Pages, Netlify, or your own web host) to publish the site online.

---

© Sharma Uniform
