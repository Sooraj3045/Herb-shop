# Herb Shop

Front-end web storefront and admin interface for an herb and spice shop built with **HTML**, **CSS**, and **JavaScript**, ready for static hosting on **GitHub Pages**[cite: 6, 8].

## Project Structure
- `index.html` — Main herb and spice storefront page
- `admin.html` — Admin interface view[cite: 6]
- `css/style.css` — Styling for the storefront and layout[cite: 6]
- `js/app.js` — Main storefront interactivity and logic[cite: 6]
- `js/admin.js` — Admin page scripts[cite: 6]
- `images/spices1.svg`, `images/spices2.svg` — Spice graphics and visual assets[cite: 6]

## Run Locally
1. Extract or clone the repository files into a folder on your computer.
2. Open `index.html` (or `admin.html`) in any modern web browser, or serve the folder with a local static server (such as VS Code's **Live Server** extension)[cite: 6].

## Deploy on GitHub Pages
1. Push the project files (`index.html`, `admin.html`, `css/`, `js/`, `images/`) to the root of your GitHub repository[cite: 6].
2. Go to **Settings → Pages** in your repository on GitHub.
3. Under **Build and deployment**, select **Deploy from a branch**, choose your branch (such as `main`) and `/ (root)`, and save.
4. Open the published `https://<your-username>.github.io/<your-repo-name>/` URL once deployment finishes.

## Notes
- Because GitHub Pages serves static front-end files directly in the browser, avoid placing sensitive credentials, API keys, or private admin secrets inside `admin.html` or `js/admin.js`[cite: 6, 8].
