# Git & Vercel Deployment Guide

## Step 1: Initialize Git Repository
```bash
cd /Users/george/sb721-service-page
git init
git add .
git commit -m "Initial commit: SB-721 landing page variations"
```

## Step 2: Create GitHub Repository
1. Go to GitHub.com
2. Click "New repository"
3. Name it: `sb721-service-page`
4. Make it public
5. Don't initialize with README (we already have files)

## Step 3: Push to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/sb721-service-page.git
git branch -M main
git push -u origin main
```

## Step 4: Deploy to Vercel
1. Go to vercel.com
2. Sign in with GitHub
3. Click "New Project"
4. Import your `sb721-service-page` repository
5. Vercel will auto-detect it's a static site
6. Click "Deploy"

## Step 5: Get Your Links
Vercel will give you URLs like:
- Main site: `https://sb721-service-page.vercel.app`
- Original: `https://sb721-service-page.vercel.app/index.html`
- High-urgency: `https://sb721-service-page.vercel.app/variation-2.html`
- Government-style: `https://sb721-service-page.vercel.app/variation-5.html`

## Alternative: Quick Deploy
If you want to skip Git, you can:
1. Zip the entire folder
2. Go to vercel.com
3. Drag and drop the zip file
4. Get instant deployment

## Files Ready for Deployment:
- ✅ index.html (original, updated)
- ✅ variation-2.html (high-urgency)
- ✅ variation-3.html (professional)
- ✅ variation-5.html (government-style)
- ✅ All CSS and JS included inline
- ✅ Mobile responsive
- ✅ No external dependencies
