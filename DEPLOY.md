# Deploy Your Portfolio to GitHub Pages

## Quick Deployment Steps:

### Step 1: Create a GitHub Repository
1. Go to https://github.com/new
2. Repository name: `ashish-portfolio` (or any name you prefer)
3. Make it **Public**
4. Click **Create repository**

### Step 2: Push Your Code to GitHub
Run these commands in your terminal (replace `YOUR_USERNAME` with your GitHub username):

```bash
# Add the remote repository (replace with your actual GitHub repo URL)
git remote add origin https://github.com/YOUR_USERNAME/ashish-portfolio.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click on **Settings** tab
3. Scroll down to **Pages** section (left sidebar)
4. Under **Source**, select `main` branch
5. Click **Save**
6. Wait 2-3 minutes for deployment

### Step 4: Get Your Live Link
Your portfolio will be live at:
```
https://YOUR_USERNAME.github.io/ashish-portfolio/
```

---

## Alternative: Deploy via GitHub Desktop
1. Download GitHub Desktop: https://desktop.github.com/
2. Open GitHub Desktop
3. Click **Add** → **Add Existing Repository**
4. Select your portfolio folder
5. Commit and push to GitHub
6. Enable GitHub Pages from repository settings

---

## What's Included in Your Portfolio:
✅ Modern, colorful design with gradient themes
✅ Fully responsive (mobile & desktop)
✅ Smooth animations and transitions
✅ All your information (About, Skills, Projects, Education, Certifications, Contact)
✅ Interactive elements (hover effects, scroll animations)
✅ Professional layout optimized for job applications
✅ No photo required - clean text-based design

## Features:
- 🎨 Beautiful gradient color scheme (purple, pink, blue)
- 📱 Mobile-friendly hamburger menu
- ⚡ Smooth scrolling navigation
- ✨ Animated skill tags and project cards
- 📊 Timeline for education
- 📬 Contact form
- 🔗 LinkedIn integration

## To Update Your Portfolio Later:
1. Edit the `index.html` file
2. Commit changes: `git commit -am "Updated portfolio"`
3. Push to GitHub: `git push`
4. Changes will auto-deploy to GitHub Pages
