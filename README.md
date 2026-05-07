# Starling Skills Website

Business website for [Starling Skills](https://starlingskills.com) — a specialist English language consultancy.

## Structure

```
/
├── index.html
├── services.html
├── methodology.html
├── who-we-are.html
├── faq.html
├── contact-us.html
├── form-submit.html
├── terms-and-conditions.html
├── contact-form-process.php
├── main.js
├── .htaccess
└── assets/
    ├── style/       # CSS stylesheets
    └── imgs/        # Images and logos
```

## Hosting

Hosted via Cloudflare Pages.

> **Note:** `contact-form-process.php` requires a PHP server and will not run on Cloudflare Pages (static hosting). Consider replacing it with [Formspree](https://formspree.io) or a Cloudflare Worker.
