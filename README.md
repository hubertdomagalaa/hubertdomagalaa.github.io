# Portfolio Website

Personal portfolio website for Hubert Domagała - AI & ML Engineer for FinTech & Crypto.

## Deployment on GitHub Pages

This website is deployed using GitHub Pages.

### Setup Instructions

1. Create a new repository on GitHub (name it something like `portfolio` or `stronawww`)
2. Push this repository to GitHub:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```
3. Enable GitHub Pages:
   - Go to your repository on GitHub
   - Click on **Settings** → **Pages**
   - Under **Source**, select **Deploy from a branch**
   - Select **main** branch and **/ (root)** folder
   - Click **Save**
4. Your site will be available at: `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`

### Local Development

To run locally:
```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

