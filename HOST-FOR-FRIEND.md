# Host Elafit on Your Friend’s GitHub

Follow **one** of the two options below.

---

## Option A: Your friend does it all (simplest)

### What you do
1. Zip the **elafit_html_site** folder (right-click → Compress, or zip from Terminal).
2. Send the zip to your friend (email, Google Drive, WeTransfer, etc.).

### What your friend does
1. Unzip the folder on their computer.
2. Open **Terminal** (Mac) or **Command Prompt** (Windows) and go into the unzipped folder, for example:
   ```bash
   cd ~/Downloads/elafit_html_site
   ```
   (They should `cd` into wherever they actually unzipped it.)

3. Run these commands (they replace **THEIR_GITHUB_USERNAME** and **elafit** if they want a different repo name):
   ```bash
   git init
   git add .
   git commit -m "Add Elafit site"
   git branch -M main
   git remote add origin https://github.com/THEIR_GITHUB_USERNAME/elafit.git
   git push -u origin main
   ```
   When asked, they sign in with **their** GitHub account.

4. On GitHub: open the repo → **Settings** → **Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - **Branch:** `main`
   - **Folder:** `/ (root)`
   - Click **Save**.

5. After 1–2 minutes, the site is live at:
   **https://THEIR_GITHUB_USERNAME.github.io/elafit/**

---

## Option B: You push to a repo your friend creates

### What your friend does first
1. On [github.com](https://github.com), create a **new repository**.
   - Name: e.g. **elafit**
   - **Public**
   - Do **not** add a README, .gitignore, or license.
2. In the new repo: **Settings** → **Collaborators** → **Add people** → add **your** GitHub username.
3. You accept the email invite from GitHub.

### What you do (on your computer)
1. Open Terminal and go to the site folder:
   ```bash
   cd /Users/yash/Downloads/elafit_html_site
   ```

2. Run (use your **friend’s** GitHub username and the repo name they chose):
   ```bash
   git init
   git add .
   git commit -m "Add Elafit site"
   git branch -M main
   git remote add origin https://github.com/FRIENDS_USERNAME/elafit.git
   git push -u origin main
   ```
   Sign in with **your** GitHub when prompted (you can push because they added you as a collaborator).

### What your friend does after you pushed
1. In the repo: **Settings** → **Pages**.
2. **Source:** Deploy from a branch → **Branch:** `main` → **Folder:** `/ (root)` → **Save**.

The site will be at: **https://FRIENDS_USERNAME.github.io/elafit/**

---

## If the repo already has a README

If the repo was created **with** a README or other files, your friend should create it **empty** (no README), or you’ll need to run:

```bash
git pull origin main --allow-unrelated-histories
```

and fix any conflicts before pushing. Easiest is to create the repo **without** a README.
