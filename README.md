# lockwoodig.com — Website Revamp

Complete rebuild of the Lockwood Investment Group website. The old WordPress/Elementor
site on Namecheap shared hosting is dead (the server refuses all connections); this
replaces it with a fast, zero-maintenance static site.

## What's here

```
site/                 ← the entire website (this folder is the web root)
  index.html            Home
  about.html            Story, values, service area
  what-we-do.html       The four audience lanes + FAQ
  team.html             Team roster
  sell.html             Seller lead-gen page + offer form
  contact.html          Contact form (interest selector) + direct info
  privacy.html          Privacy policy
  thanks.html           Form success page
  404.html              Not-found page
  robots.txt, sitemap.xml
  css/main.css          Design system — edit the :root tokens to retheme
  js/main.js            Nav toggle, scroll reveals, form intent preselect
  assets/favicon.svg    "L" tile favicon (the wordmark doesn't shrink to 16px)
brand/                ← original logo reference (lockwood_logo_raw.jpg); the
                        header/footer lockup recreates it in live Raleway text
.claude/launch.json   ← local preview: python -m http.server 8741
```

**Brand:** original Lockwood palette recovered from the archived site — charcoal
`#252829`, yellow `#FAE600`, slate `#516C73`, gray `#F0F1F1`, cream `#FFFDE9`.
Fonts: Fraunces (display) + Inter (body), loaded from Google Fonts.

## Preview locally

```bash
python -m http.server 8741 --directory site
```

Then open http://localhost:8741.

## Forms — one-time activation required

Both forms (sell.html, contact.html) POST to **formsubmit.co**, which forwards
submissions to **dan@lockwoodig.com** with no account or backend needed.
**The first submission triggers a confirmation email to dan@lockwoodig.com —
someone must click the activation link in it once.** After that, submissions
flow normally and redirect to /thanks.html.

To change the destination address, replace `formsubmit.co/dan@lockwoodig.com`
in both forms.

## Team preview

Live at **https://lockwoodig.github.io/lockwoodig-website/** (GitHub Pages,
repo `LockwoodIG/lockwoodig-website`, served from the `gh-pages` branch).
To update the preview after editing `site/`:

```bash
git add -A && git commit -m "update site" && git branch -D gh-pages ; git subtree split --prefix site -b gh-pages && git push -f origin gh-pages
```

Note: the preview's forms are wired for production — a submission there will
trigger the formsubmit.co activation email and then redirect to
lockwoodig.com/thanks.html (dead until launch). Tell reviewers to skip
submitting the forms.

## Deploying

The site is plain static files — any host works:

1. **Cloudflare Pages / Netlify (recommended, free).** Drag-and-drop the `site/`
   folder (Netlify Drop) or connect a repo. Then point DNS for lockwoodig.com
   at the host per their instructions.
2. **Existing Namecheap cPanel hosting.** Upload the contents of `site/` to
   `public_html/`. Note: the old server currently refuses connections entirely —
   the hosting plan/firewall needs attention first, and the WordPress install
   should be removed.
3. **DNS:** lockwoodig.com currently points to 162.213.251.199 (Namecheap
   shared hosting). Whatever host is chosen, update the A/CNAME records at the
   registrar accordingly.

## Pre-launch checklist

- [ ] Activate formsubmit.co (submit a test form, click the confirm link sent to dan@)
- [ ] Review team page titles/bios with the team (drafted from internal notes)
- [ ] Confirm (678) 458-4517 is still the right public number
- [ ] Optional: add real property/team photography (site is designed to work without it)
- [ ] Optional: og-image for social sharing previews
