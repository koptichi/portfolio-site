# Prompt to give to Claude (Claude Code)

Copy everything between the lines into Claude Code, opened in this folder.

---

I want to put my personal portfolio online. This folder contains everything:

- `index.html` — the approved design, complete and working (desktop and phone). It is the reference: the final site must look and read exactly like it.
- `assets/` — my photo, my CV (PDF) and every logo used on the page.
- `DESIGN.md` — colours, fonts, spacing and components of the design.
- `README.md` — the list of elements and what each file is for.

Please:

1. **Turn `index.html` into a clean static site** that I can maintain. Keep plain HTML and CSS (no framework needed), with:
   - the inline styles moved into one `styles.css`, using CSS variables for the colours and fonts in `DESIGN.md`;
   - the same sections in the same order: navigation pill, hero, About me, Projects (01 Company projects, 02 Consulting and client work, 03 Personal products), Experience with Education / Certifications / Awards, Contact, footer;
   - all text kept word for word. Do not invent projects, numbers, clients or testimonials.
2. **Keep it responsive.** Test at 390 px (phone), 768 px (tablet) and 1440 px (desktop). No horizontal scroll on a phone; body text at least 16 px.
3. **Make the navigation work.** The four links (About, Projects, Experience, Contact) scroll smoothly to their section. Make the nav pill stay at the top of the screen when scrolling (sticky), with a white background and a soft shadow.
4. **Optimise the assets.** Convert the photo and PNG logos to WebP (keep the originals as fallback), add `width` and `height` to every image, and lazy-load everything below the hero.
5. **Accessibility and SEO.** Alt text on every image (logos: the product name), visible focus styles, colour contrast AA, one `h1`, logical headings. Keep the `<title>`, description and Open Graph tags; add `sitemap.xml`, `robots.txt` and a favicon made from my photo.
6. **Links.** Both « Download CV » buttons download `assets/CV-Kop-Tichi-Marcel-Rodrigue.pdf`. External links (Google Play, naladesk.com, Vigile, yodafidelite.com, aquacam.net, LinkedIn, X, Instagram) open in a new tab with `rel="noopener"`. The email and WhatsApp links must work on a phone.
7. **Deploy.** Prepare the site for free hosting on Vercel or Netlify (whichever is simplest), and give me the exact steps to publish it and to connect my own domain later.

When you are done, show me screenshots at 390 px and 1440 px, and list anything you could not do.

---
