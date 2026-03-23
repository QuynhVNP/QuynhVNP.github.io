# 🚀 Launch Your Personal Website on GitHub Pages (Free)

## What you get
- Free hosting at: `https://yourusername.github.io`
- Custom domain support (e.g. `yourname.dev` — costs ~$10/yr if you want it)
- Automatic HTTPS / SSL certificate
- Deploy by just pushing code

---

## Step 1: Set up Git locally (if not done)

```bash
# Check if git is installed
git --version

# If not, install from: https://git-scm.com
# Then configure your identity:
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Step 2: Create a GitHub account

Go to https://github.com and sign up.
Pick a username — it will be part of your URL: `https://USERNAME.github.io`

---

## Step 3: Create the repository

1. Click the **+** icon (top right) → **New repository**
2. Name it **exactly**: `USERNAME.github.io`
   - Replace USERNAME with your actual GitHub username
   - Example: if username is `alexchen`, name it `alexchen.github.io`
3. Set to **Public**
4. **Do NOT** check "Initialize with README"
5. Click **Create repository**

---

## Step 4: Upload your website files

### Option A: Drag & drop (easiest, no terminal needed)
1. In your new repo, click **"uploading an existing file"**
2. Drag ALL your website files (index.html, blog/ folder, etc.)
3. Click **Commit changes**

### Option B: Terminal (recommended)
```bash
# Navigate to your website folder
cd /path/to/your/website

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "Initial commit: personal website"

# Connect to GitHub (replace USERNAME)
git remote add origin https://github.com/USERNAME/USERNAME.github.io.git

# Push!
git branch -M main
git push -u origin main
```

---

## Step 5: Enable GitHub Pages

1. In your repo, click **Settings** (top tab)
2. In the left sidebar → **Pages**
3. Under "Source": select **Deploy from a branch**
4. Branch: **main**, Folder: **/ (root)**
5. Click **Save**

⏳ Wait 1–3 minutes. Then visit: `https://USERNAME.github.io`

---

## Step 6 (Optional): Custom domain

Want `alexchen.dev` instead of `alexchen.github.io`?

### Buy a domain
- Namecheap (~$10/yr): https://namecheap.com
- Porkbun (cheapest): https://porkbun.com
- Google Domains: https://domains.google

### Connect it
1. In your domain registrar, add these **A records** (DNS settings):
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
2. Add a **CNAME record**:
   ```
   www → USERNAME.github.io
   ```
3. In GitHub Pages settings → enter your custom domain
4. Check "Enforce HTTPS"
5. Wait 10–30 minutes for DNS to propagate

---

## Updating your site later

Whenever you want to update content:

```bash
# Make your changes to HTML files, then:
git add .
git commit -m "Update blog post"
git push
```

Your site updates automatically within 1–2 minutes.

---

## File structure reminder

```
USERNAME.github.io/
├── index.html          ← Main page (home, about, blog, projects, contact)
├── blog/
│   ├── post1.html      ← Individual blog posts
│   ├── post2.html
│   └── ...
└── DEPLOY.md           ← This file (can delete before publishing)
```

---

## Need help?
- GitHub Pages docs: https://docs.github.com/en/pages
- GitHub community forum: https://github.com/orgs/community/discussions
