# BookBunny website

A fast, five-page static site (no build step, no database).

Pages: `index.html` (Home), `services.html`, `work.html`, `about.html`, `contact.html`

## 1. Add your real contact details (2 minutes)

Open `assets/site.js` and edit the top of the file:

```js
var BB = {
  email: "hello@example.com",   // your real email
  whatsapp: "8801XXXXXXXXX",    // country code + number, digits only
  fiverr: "https://www.fiverr.com/thebookbunny"
};
```

This one change updates every email button, WhatsApp button, the floating WhatsApp
button, the footer and the contact form. Until you replace the placeholders, the
buttons simply send visitors to the contact page.

## 2. Put your real artwork on the Work page

`work.html` currently shows original line-art style previews. To use your own samples,
replace each `<svg>…</svg>` inside a `<div class="art">` with:

```html
<img src="assets/work/your-file.jpg" alt="Describe the illustration">
```

Only publish samples you have the right to show (get client permission for delivered work).

## 3. Put it online

Upload the whole folder to any static host (Vercel, Netlify, Cloudflare Pages, GitHub
Pages), then point your own domain at it.

## Notes

- The contact form opens the visitor's own email app or WhatsApp with their details
  pre-filled. For a form that submits without opening an app, connect a service such
  as Formspree or Netlify Forms.
- `assets/brand/logo.png` is your logo, cropped to a transparent circle. If you have a
  larger or vector version, replace this file for sharper results on high-density screens.
- Set your real domain in the page `<head>` (canonical + `og:image` full URL) after
  you publish, so link previews on social media show the share image.
