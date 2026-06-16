# Taranjot Singh — Portfolio

A single-page HR & Operations portfolio site, built with plain HTML/CSS (no build step required).

## View it locally
Just open `index.html` in any browser.

## Deploy free on GitHub Pages

1. **Create a new repository** on GitHub — name it whatever you like (e.g. `portfolio`, or `taranjot-singh.github.io` for a root domain — see note below).

2. **Upload these files** to the repo:
   - `index.html`
   - `README.md` (optional, just for reference)

   You can do this two ways:
   - **Web upload (easiest):** On the repo page, click "Add file" → "Upload files", drag in `index.html`, commit.
   - **Git command line:**
     ```
     git init
     git add index.html README.md
     git commit -m "Initial portfolio"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
     git push -u origin main
     ```

3. **Turn on GitHub Pages:**
   - Go to your repo → **Settings** → **Pages** (left sidebar).
   - Under "Build and deployment" → Source, select **Deploy from a branch**.
   - Branch: select **main**, folder: **/ (root)**. Click **Save**.

4. **Wait 1–2 minutes**, then refresh that Pages settings page — it will show your live URL, typically:
   ```
   https://YOUR-USERNAME.github.io/YOUR-REPO/
   ```

### Note on the special "root" repo name
If you name the repository exactly `YOUR-USERNAME.github.io` (replace with your actual GitHub username), GitHub automatically serves it at `https://YOUR-USERNAME.github.io/` with no extra path — slightly cleaner for a personal portfolio link. Any other repo name still works fine, just with `/repo-name/` appended to the URL.

## Updating content later
Open `index.html` in any text editor (or directly on GitHub via the pencil/edit icon), edit the text inside the relevant `<section>`, and commit. Changes go live on Pages within a minute or two.

## Customizing
- Contact info is in the `<header class="masthead">` block near the top.
- Each resume section (Experience, Projects, Skills, Education, Languages, Interests) is its own `<section>` — easy to find and edit independently.
- Colors/fonts are defined once at the top of the `<style>` block under `:root` if you want to adjust the palette.
