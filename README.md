# Astral Archive

Astral Archive is a static personal portfolio and archive website built with HTML, CSS, and JavaScript. It features an animated entrance screen, immersive background visuals, an audio-driven homepage, editable profile/skills/projects data, and a simple admin login interface.

## Project Overview

- **Landing page:** `index.html` with video background, entrance animation, and an entry button.
- **Archive homepage:** `indexhome.html` shows biography, skills, projects, and audio playback.
- **Admin area:** `login.html` and `admin.html` provide a basic login/admin flow for managing content locally via browser storage.
- **Local data management:** `storage.js` stores profile, skills, and projects in `localStorage` and session state in `sessionStorage`.
- **Styling:** `style.css` plus inline page styles provide the full visual experience.
- **Script logic:** `app.js` handles page initialization, UI rendering, and the music playlist.

## Features

- Custom visual design with dark, cinematic theme
- Background video and ambient audio
- Dynamic profile, skills, and project rendering
- Admin login with default credentials
- Fully client-side static website, ready for GitHub Pages

## Default Admin Credentials

- Username: `alex`
- Password: `alex123`

## How to Run Locally

1. Open `index.html` in your browser.
2. Click `ENTER ARCHIVE` to navigate to the main site.
3. Use the admin login link to access `admin.html`.

> Note: The site runs fully in the browser and does not require a server.

## GitHub Deployment

This project is ready to publish using GitHub Pages. Since the repository contains a static HTML website, GitHub Pages can serve `index.html` directly from the repository root.

### Recommended workflow

```bash
# Initialize the repository
git init
git add .
git commit -m "Initial commit"
git branch -M main
# Replace USERNAME and REPO with your GitHub values
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main
```

### Enable GitHub Pages

1. Open the repository on GitHub.
2. Go to `Settings` > `Pages`.
3. Select the `main` branch and the `/ (root)` folder.
4. Save and wait for GitHub to publish the site.

Your website will be available at:

```text
https://USERNAME.github.io/REPO/
```

## GitHub Actions Deployment

A GitHub Actions workflow is included at `.github/workflows/pages.yml` to automatically publish the site when changes are pushed to `main`.

## Notes

- Keep all existing `assets/` files in the repository to preserve audio and images.
- If you want to customize the site later, edit `indexhome.html`, `style.css`, and `storage.js`.

---

### Project Files

- `index.html` - entrance landing page
- `indexhome.html` - main archive homepage
- `login.html` - admin login page
- `admin.html` - admin interface
- `app.js` - page initialization and UI logic
- `storage.js` - local storage data manager
- `style.css` - site-wide styling
- `assets/` - audio, images, and project media
