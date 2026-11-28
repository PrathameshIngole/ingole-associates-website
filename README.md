# Ingole Associates — Portfolio Website

Official portfolio website for **Ingole Associates** (**Rajesh Ingole** — Civil Engineer & Interior Designer).

- **Mobile / WhatsApp:** `+91 8308057237`
- **Email:** `rajeshingole61@gmail.com`
- **Live Site (Firebase Hosting):** https://ingole-associates.web.app

## Repository Structure

- `website/index.html` — Responsive single-page website with hero slideshow, Day-to-Night Terrace Onyx Bar Lighting Lab, filterable 49-view non-repeating Design Portfolio gallery, interactive Lightbox, and consultation inquiry form.
- `website/images/` — 54 deduplicated, border-cropped portfolio renders served by the live site.
- `StudioShra_separated_images/`, `terrace/`, `terrace & rest room/`, `*.jpeg` — Original source render archives preserved alongside the built site.
- `firebase.json` & `.firebaserc` — Firebase Hosting configuration targeting `website/` on project `ingole-associates`.

## Local Preview & Deployment

Preview locally:

```bash
python -m http.server 8000 --directory website
```

Deploy updates to Firebase Hosting:

```bash
npx -y firebase-tools@latest deploy --only hosting
```
