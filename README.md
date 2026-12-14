# Rahul Sarkar | Portfolio

Personal portfolio site for Rahul Sarkar, Lead Product Manager working on Identity, Platform, and AI products. It covers experience, skills, and three AI projects built alongside the full-time role.

Live site: https://rahul-007.github.io

## What's on the site

- **Hero:** positioning, headline metrics, and links to the résumé, LinkedIn, GitHub, and email.
- **Built with AI:** AI Vantage (AI news desk), AI Fitness Companion (RAG-based fitness app), and AI PM Prep (interview prep tool).
- **Experience:** career timeline with the metrics from the résumé.
- **Skills:** grouped by evidence, each linked to a project or role.
- **About:** background and mentorship.
- **Writing:** LinkedIn articles and posts.
- **Contact:** email, phone, LinkedIn, GitHub, and résumé download.

## Tech

Plain HTML, CSS, and vanilla JavaScript. There is no build step and no dependencies.

## Project structure

```
index.html        Single-page site (all sections)
styles.css        Design system and responsive layout
script.js         Mobile navigation toggle
assets/
  images/         Project cover images
  resume/         Résumé PDF
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy to GitHub Pages

The site is served from the `main` branch, root folder, of the repository `rahul-007.github.io`.

1. Push the files to the `main` branch.
2. In the repo, go to **Settings → Pages**.
3. Set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.

Changes go live within a few minutes of each push.

## Updating content

- **Text and metrics:** edit `index.html`. Keep the metrics in line with the résumé.
- **Styling:** edit `styles.css`. Colors are CSS variables in `:root`.
- **Résumé:** replace `assets/resume/Rahul-Sarkar-Resume.pdf` with the new version, keeping the same file name.
- **Project images:** replace the files in `assets/images/`, keeping the same file names.

## Contact

- Email: p18rahuls@iima.ac.in
- LinkedIn: https://www.linkedin.com/in/p18rahuls/
- GitHub: https://github.com/rahul-007
