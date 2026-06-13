# Homaira Tausif Surovi — Portfolio Website

A simple HTML/CSS/JS portfolio website built from your CV, including:
- Hero introduction
- About / contact info
- Experience timeline (DIU Law Dept. + TACTSOFT internship)
- Featured project (Care On Spot)
- Research publication & education
- Skills
- Convocation photo gallery
- Contact footer with DIU logos

## Folder structure
```
portfolio/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── profile1.jpg
    ├── profile2.jpg
    ├── convo1.jpg ... convo6.jpg
    ├── diu-logo.png
    └── diu-law-logo.png
```

## Run locally in VS Code
1. Open the `portfolio` folder in VS Code.
2. Install the **Live Server** extension (if you don't have it).
3. Right-click `index.html` → **Open with Live Server**.
   (Or just double-click `index.html` to open it in your browser.)

## Customize
- Edit text directly in `index.html`.
- Colors, fonts, spacing are in `style.css` under `:root` (top of file).
- To add/replace photos, drop new images into `assets/` and update the `src="assets/..."` paths in `index.html`.

---

## Host for free on GitHub Pages

### 1. Create a GitHub repository
1. Go to https://github.com and log in (use your account: Tausif-surovi).
2. Click the **+** icon (top right) → **New repository**.
3. Name it something like `portfolio` (or `your-username.github.io` if you want it as your main site).
4. Set it to **Public**, do NOT add a README (you already have one), then click **Create repository**.

### 2. Upload your project
**Option A — using GitHub website (easiest, no terminal):**
1. On the new repo page, click **uploading an existing file**.
2. Drag and drop the entire contents of the `portfolio` folder (index.html, style.css, script.js, README.md, and the `assets` folder with all images).
3. Scroll down, write a commit message like "Initial portfolio upload", and click **Commit changes**.

**Option B — using Git in VS Code terminal:**
```bash
cd path/to/portfolio
git init
git add .
git commit -m "Initial portfolio upload"
git branch -M main
git remote add origin https://github.com/Tausif-surovi/portfolio.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. In your repository, go to **Settings** → **Pages** (left sidebar).
2. Under **Build and deployment** → **Source**, select **Deploy from a branch**.
3. Under **Branch**, choose `main` and folder `/ (root)`, then click **Save**.
4. Wait 1–2 minutes. GitHub will show a green box with your live URL:
   ```
   https://tausif-surovi.github.io/portfolio/
   ```
   (If your repo is named `your-username.github.io`, the URL will simply be
   `https://your-username.github.io/`.)

### 4. Updating the site later
Any time you edit files and push/upload again, GitHub Pages automatically
rebuilds the live site within a minute or two.

---

Built with plain HTML, CSS, and JavaScript — no build tools or frameworks required.
