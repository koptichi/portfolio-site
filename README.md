# Portfolio — Marcel Rodrigue Kop Tichi

## What is in this folder
| File | What it is |
| --- | --- |
| `index.html` | The approved page, ready to open in a browser. Reference for the final site. |
| `PROMPT.md` | The prompt to paste into Claude Code to turn it into a maintained site and put it online. |
| `DESIGN.md` | Colours, fonts and components. |
| `assets/photo-rodrigue.jpg` | Profile photo (hero, footer, favicon). |
| `assets/CV-Kop-Tichi-Marcel-Rodrigue.pdf` | CV behind the « Download CV » buttons. |
| `assets/logo-yoda.svg` | Yoda logo (Personal products). |
| `assets/logo-nala.png` | Nala logo. |
| `assets/logo-vigile.png` | Vigile logo. |
| `assets/logo-onbush.png` | Onbush 237 logo. |
| `assets/logo-lafina.png` | Lafina logo (Consulting). |
| `assets/logo-aquacam.svg` | Aquacam logo (Consulting). |
| `assets/logo-saar-vie.png` | SAAR VIE logo (Company projects, Experience). |
| `assets/logo-symphoni-social.png` | Symphoni Social logo (Experience). |
| `assets/logo-polytech-douala.jpg` | École Nationale Supérieure Polytechnique de Douala logo (Education). |

## Links used on the page
- SAAR VIE app: https://play.google.com/store/apps/details?id=com.mobile.saarvie&hl=en-GB
- Nala: https://naladesk.com/ · Vigile: https://vigile.symphonisocial.com/ · Yoda: https://yodafidelite.com/ · Aquacam: https://aquacam.net/
- LinkedIn: https://www.linkedin.com/in/marcel-rodrigue-kop-tichi · X: https://x.com/kop_tichi · Instagram: https://www.instagram.com/kop_tichi
- Email: rodriguetichi@gmail.com · WhatsApp: https://wa.me/237677606169

## Still to do before publishing
- The CV misspells the name « RODRIGE » (missing U): replace the PDF with a corrected one, same file name.
- Aquacam card: add one line on your role once decided.
- CAPM: change « exam December 2026 » to « Certified » after the exam.
- A domain name (for example kop-tichi.com) if you want your own address.

---

## The website (`site/` folder)
`site/` is the finished website, the only folder you publish. The root `index.html` and `assets/` are kept unchanged as the approved reference.

| File | What it is |
| --- | --- |
| `site/index.html` | The page: all the text, in the same order as the reference. |
| `site/styles.css` | All the styles. Colours and fonts are variables at the top (`--blue`, `--navy`, `--orange`…). |
| `site/assets/` | Photo (hero only, shown in black and white), CV and logos, plus `.webp` versions (smaller files). The originals are the fallback for old browsers. |
| `site/favicon.ico`, `favicon-16.png`, `favicon-32.png`, `logo-mk.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Your MK logo as the browser and phone icon. `logo-mk.svg` is also the logo in the footer. |
| `site/robots.txt`, `site/sitemap.xml` | For search engines. |
| `site/_headers` | Hosting settings (Cloudflare Pages): forces the CV to download (also on iPhone), plus basic security headers. |
| `screenshots/` | The site at 390 px, 768 px and 1440 px (kept on this computer only, not in git). |

### Common edits
- **Replace the CV**: put the new PDF in `site/assets/` with the same name, `CV-Kop-Tichi-Marcel-Rodrigue.pdf`.
- **CAPM passed**: in `site/index.html`, search for `exam December 2026` and replace it.
- **Change a colour**: edit the variable at the top of `site/styles.css`. It applies everywhere.
- **Photo in colour again**: in `site/styles.css`, delete `filter: grayscale(100%);` on `.ticket-photo`.
- **Replace the photo or a PNG logo**: replace both the original file and its `.webp` version (same name). Or delete the `.webp` file and its `<source …>` line in `index.html`.

## Hosting: GitHub + Cloudflare Pages (free, no badge)
The code lives on GitHub (repo `portfolio-marcel`). Cloudflare Pages publishes the `site/` folder at **https://kop-tichi.pages.dev** each time you push to the `main` branch.

### Publish a change
1. Edit the files in `site/`.
2. Commit and push:
   ```
   git add -A
   git commit -m "Describe the change"
   git push
   ```
3. About one minute later the change is live. You can follow it in Cloudflare → **Workers & Pages → kop-tichi → Deployments**.

### Cloudflare settings (already set when the project was created)
| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Build command | *(empty)* |
| Build output directory | `site` |

If the project name `kop-tichi` was taken and Cloudflare gave another address, replace `https://kop-tichi.pages.dev` with it in `site/index.html` (4 places, near the top), `site/sitemap.xml` and `site/robots.txt`.

## Connect your own domain later (for example kop-tichi.com)
1. Buy the domain. The simplest option is Cloudflare itself (**Domain Registration → Register Domains**), sold at cost, and its DNS is then set up automatically. Any registrar works too.
2. In Cloudflare: **Workers & Pages → kop-tichi → Custom domains → Set up a custom domain**, type `kop-tichi.com`, and follow the steps. Then do the same for `www.kop-tichi.com`.
   - If the domain was bought elsewhere, Cloudflare asks you to add the domain to Cloudflare and change the **nameservers** at your registrar to the two it shows.
3. Wait for activation (minutes, sometimes a few hours). HTTPS is automatic.
4. Replace `https://kop-tichi.pages.dev` with `https://kop-tichi.com` in `site/index.html` (4 places), `site/sitemap.xml` and `site/robots.txt`, then commit and push.
5. Optional: submit `https://kop-tichi.com/sitemap.xml` in Google Search Console.
