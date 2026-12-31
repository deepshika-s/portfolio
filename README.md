# portfolio
# Data Science Portfolio

A simple, responsive personal portfolio built with plain HTML and CSS. It has no build step and no dependencies, so it can be deployed on Vercel as a static site.

## Features

- About, Projects, Skills and Contact sections
- Responsive grid layout for project cards
- Automatic dark mode based on the visitor's system setting
- Links to GitHub, LinkedIn and email

## Project structure

```
portfolio/
├── index.html   # Page content: about, projects, skills, contact
├── style.css    # Layout, colours and dark mode
└── README.md    # This file
```

## Run locally

No installation is needed. Open `index.html` in any browser, or serve the folder with a simple local server:

```bash
cd portfolio
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. Sign in at [vercel.com](https://vercel.com) with GitHub and click **Add New → Project**.
3. Select the repository and click **Deploy**. No build settings are needed.
4. Vercel gives you a live URL such as `your-portfolio.vercel.app`.

Every push to the connected branch triggers a new deployment automatically.

## Customise

- **Personal details:** edit the name, headline, about text, email, LinkedIn and GitHub links in `index.html`.
- **Projects:** duplicate an `<article class="card">` block in the projects section for each new project. Update the title, description, tags and link.
- **Colours:** change the variables at the top of `style.css` (`--accent`, `--bg`, and so on).
- **CV:** place `cv.pdf` in the folder and link to it with `<a href="cv.pdf">Download CV</a>`.
- **Photo:** add `profile.jpg` and an `<img>` tag in the hero section.
--**
## Tech stack

- HTML5
- CSS3 (custom properties, CSS Grid, media queries)
- Hosted on Vercel

## Licence

Free to use and adapt for your own portfolio.
