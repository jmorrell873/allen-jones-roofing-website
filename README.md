# Allen & Jones Roofing — Website

A simple, static five-page website for **Allen & Jones Roofing** in Buffalo, NY. Built with plain HTML, Tailwind CSS (CDN), and a small `js/main.js` for the mobile menu and copyright year.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — hero, service highlights, about snippet |
| `about.html` | Company story (placeholder copy to edit) |
| `services.html` | Three services with descriptions |
| `contact.html` | Formspree contact form + phone |
| `reviews.html` | Three review cards (fill in from Google) |

## Local preview

Open any `.html` file in your browser, or run a quick local server:

```bash
# Python 3
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy on Netlify

1. **Create a Netlify account** at [https://www.netlify.com](https://www.netlify.com) if you don’t have one.

2. **Deploy this folder** using one of these options:

   **Option A — Drag and drop**
   - Zip this project folder (all HTML files, `js/`, `favicon.ico`, etc.).
   - In the Netlify dashboard, go to **Sites → Add new site → Deploy manually**.
   - Drag the zip onto the deploy zone.

   **Option B — Git (recommended for updates)**
   - Push this folder to a GitHub (or GitLab/Bitbucket) repository.
   - In Netlify: **Add new site → Import an existing project**.
   - Connect your repo.
   - Build settings for a static site with no build step:
     - **Build command:** leave empty
     - **Publish directory:** `.` (project root) or the folder that contains `index.html`
   - Click **Deploy site**.

3. **Custom domain (optional)**
   - In your site’s **Domain settings**, add your domain and follow Netlify’s DNS instructions.

4. **HTTPS** is enabled automatically on Netlify.

No `npm install` or build command is required—Netlify serves the files as-is.

## Formspree — swap the placeholder

The contact form on `contact.html` posts to Formspree. Until you add your real form ID, submissions will not work.

1. Sign up at [https://formspree.io](https://formspree.io) and create a new form.
2. Copy your form endpoint (it looks like `https://formspree.io/f/xxxxxxxx`).
3. Open `contact.html` and find the `<form>` tag:

   ```html
   action="https://formspree.io/f/PASTE_FORMSPREE_ID_HERE"
   ```

4. Replace `PASTE_FORMSPREE_ID_HERE` with your actual form ID (the part after `/f/` in your Formspree URL), **or** paste the full URL Formspree gives you:

   ```html
   action="https://formspree.io/f/yourActualId"
   ```

5. Save, redeploy to Netlify (or refresh locally), and send a test message from the contact page.

6. In the Formspree dashboard, confirm the submission arrived and adjust notification email settings there.

## Editing content

- **About / services / reviews:** Search for `<!-- EDIT:` comments in the HTML files.
- **Colors:** Tailwind theme extensions are in a `<script>` block at the top of each page (`warm` neutrals, `accent` amber).
- **Phone:** Shown as `(716) 994-7663`; links use `tel:7169947663`.

## Files

```
index.html
about.html
services.html
contact.html
reviews.html
favicon.ico
js/main.js
README.md
```
