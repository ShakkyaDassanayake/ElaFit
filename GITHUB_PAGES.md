# Host Elafit on GitHub Pages

Your site is ready for GitHub Pages. Use the section that fits your situation.

---

## Hosting on your friend’s GitHub

You have the site files; your friend has the GitHub account. Two ways to do it:

### Option A: Your friend does everything (easiest)

1. **You:** Zip the **elafit_html_site** folder and send it to your friend (email, Drive, WeTransfer, etc.).
2. **Your friend:** Unzips the folder, then follows the steps below starting at **“2. Create a new repository”**, using **their** GitHub username. They run the git commands on their computer from the unzipped folder and turn on Pages in their repo Settings.

The site will live at **`https://FRIENDS_USERNAME.github.io/REPO_NAME/`** (e.g. `https://alex.github.io/elafit/`).

---

### Option B: You push to their repo (they add you first)

1. **Your friend:** Creates a new repo on GitHub (e.g. name: `elafit`), **Public**, and leaves it empty (no README).
2. **Your friend:** In the repo → **Settings** → **Collaborators** → **Add people** → adds your GitHub username. You accept the invite.
3. **You:** On your computer, from the **elafit_html_site** folder, run:
   ```bash
   cd /Users/yash/Downloads/elafit_html_site
   git init
   git add .
   git commit -m "Add Elafit site for GitHub Pages"
   git branch -M main
   git remote add origin https://github.com/FRIENDS_USERNAME/REPO_NAME.git
   git push -u origin main
   ```
   Use your friend’s GitHub username and the repo name they chose. When prompted, sign in with **your** GitHub account (you have access because they added you).
4. **Your friend:** In the repo → **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: **main** → Folder: **/ (root)** → **Save**.

The site will be at **`https://FRIENDS_USERNAME.github.io/REPO_NAME/`**.

---

## Hosting on your own GitHub

---

## 1. Create a GitHub account (if you don’t have one)

Go to [github.com](https://github.com) and sign up.

---

## 2. Create a new repository

1. Click **“+”** (top right) → **“New repository”**.
2. **Repository name:** e.g. `elafit` or `elafit-site` (this becomes part of your URL).
3. Choose **Public**.
4. **Do not** add a README, .gitignore, or license (you already have files to push).
5. Click **“Create repository”**.

---

## 3. Push your site files to the repo

Open Terminal (or Command Prompt) and run these commands from your **elafit_html_site** folder (replace `YOUR_USERNAME` and `YOUR_REPO` with your GitHub username and repo name):

```bash
cd /Users/yash/Downloads/elafit_html_site

git init
git add .
git commit -m "Add Elafit site for GitHub Pages"

git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

When prompted, sign in with your GitHub account (or use a [Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) if you use 2FA).

---

## 4. Turn on GitHub Pages

1. In your repo on GitHub, go to **Settings** → **Pages** (left sidebar).
2. Under **“Build and deployment”**:
   - **Source:** select **“Deploy from a branch”**.
   - **Branch:** choose **`main`** (or `master` if you used that).
   - **Folder:** choose **“/ (root)”**.
3. Click **Save**.

---

## 5. Open your site

After a minute or two, your site will be live at:

**`https://YOUR_USERNAME.github.io/YOUR_REPO/`**

Example: if your username is `johndoe` and the repo is `elafit`, the URL is:

**`https://johndoe.github.io/elafit/`**

---

## Optional: Use a custom domain

In **Settings → Pages**, you can add a custom domain (e.g. `elafit.com`) and follow GitHub’s instructions to point your domain’s DNS to GitHub Pages.

---

## Summary

| Step | Action |
|------|--------|
| 1 | Sign up at github.com |
| 2 | Create a new **public** repo (e.g. `elafit`) |
| 3 | From `elafit_html_site`, run the `git` commands above (with your username/repo) |
| 4 | **Settings → Pages** → Source: **Deploy from branch** → Branch: **main** → Folder: **/ (root)** → Save |
| 5 | Visit `https://YOUR_USERNAME.github.io/YOUR_REPO/` |

Your Elafit site will be hosted for free on GitHub Pages.
