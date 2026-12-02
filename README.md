# CampusCare

CampusCare is a responsive, static campus issue reporting and tracking demo. Students can submit a concern with a category and location, browse reports, filter by category or status, and see progress counts. The demo admin control can change report statuses.

## Run locally

Open `index.html` in a modern browser. No build tools or dependencies are required.

## Publish with GitHub Pages

1. Create a **public** GitHub repository named `CampusCare`.
2. Upload the contents of this folder to the repository root and commit them to `main`.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/(root)`, and save.
5. Wait for the Pages deployment, then open `https://YOUR-USERNAME.github.io/CampusCare/`.

## Demo limitations

This is a front-end demonstration. It stores report data in the current browser's `localStorage`; it has no shared database, real user accounts, or server-side administrator security. The “Admin demo” control is intentionally public and must not be treated as authentication. Sample reports are included to make the interface visible on first load. Browser storage can be cleared by the user.

## Project files

- `index.html` — complete app (HTML, CSS, JavaScript)
- `README.md` — setup and publishing instructions
- `LICENSE` — MIT License
- `.gitignore` — common editor and operating system files
