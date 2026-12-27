Personal Website made for Binu John Mathews by Jijish Thomas

# Binu Vocal Trainer Website

Static website for Binu John Mathews, vocal trainer, performer, lyricist and composer from Kerala, India. The 2027 campaign highlights personalised online vocal learning for children, teenagers and adults, from beginners through advanced singers.

## Preview locally

There is no build step or package installation. Open `index.html` in a browser, or use a local static HTTP server from the repository root. For example, with Node.js available:

```powershell
npx --yes http-server .
```

Open the localhost URL printed by the server (usually `http://127.0.0.1:8080`) and stop it with Ctrl+C. Internet access is needed for externally loaded fonts and Bootstrap assets.

## Project files

- `index.html` — homepage, trainer introduction, programmes, online training details, existing performance gallery, FAQ and enquiry links.
- `about.html` — verified trainer biography, career experience and contact details.
- `blog.html` — existing performance links and vocal-training notes.
- `assets/css/styles.css` — shared responsive styling; the campaign additions extend the existing styles.
- `assets/js/template.js` — existing sticky navigation, smooth scrolling, parallax and reduced-motion-aware reveal effects.
- `assets/images/` — existing instructor portrait, service imagery and performance thumbnails.
- `CNAME`, `robots.txt`, `sitemap.xml`, `site.webmanifest` and favicon files — domain, search-crawler and browser metadata.
- `single.html`, `sidebar-left.html`, `sidebar-right.html` — older template pages; excluded from search crawling in `robots.txt`.

## Enquiries

Programme cards open WhatsApp at +91 80781 21408 with the selected programme included in a draft message. The visitor reviews and sends it in WhatsApp. The site does not store enquiries or confirm that a message was sent. Phone and email links are also available. Keyboard lesson and choir workshop enquiries remain available from the homepage.

## Publish

The repository is a static site and has no application build or automated test command. If GitHub Pages is enabled for the repository, its source branch and root folder are selected under **Settings → Pages**. `CNAME` specifies `binuvocaltrainer.com`; the GitHub Pages setting, DNS and HTTPS should be checked in GitHub and with the domain provider before publishing.

Before a release, preview the homepage, About and Media pages on desktop and mobile, follow each programme enquiry link, check existing YouTube links, and verify that the published sitemap and custom domain resolve correctly.
