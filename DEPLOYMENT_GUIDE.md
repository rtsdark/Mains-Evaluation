# 🚀 MainsEval - Deployment Guide

## For Non-Technical Users (Step-by-Step)

This guide will help you deploy your MainsEval application to the cloud so you can access it from anywhere and store up to 500+ answer sheets safely.

---

## 📋 What You'll Need (FREE options available)

1. **Cloud Database** - Stores all your sheet records, evaluations, user data
2. **Cloud File Storage** - Stores the actual PDF/image files (up to 10GB free)
3. **App Hosting** - Makes your website accessible from anywhere

**Estimated Cost: $0/month** (using free tiers)

---

## Step 1: Create a Cloud Database (TiDB Cloud - FREE)

TiDB Cloud gives you a MySQL-compatible database with **5GB free storage**.

1. Go to **https://tidbcloud.com**
2. Click **"Get Started Free"** and sign up with Google/GitHub/email
3. Create a **Serverless Tier** cluster (it's free)
4. Choose region: **AWS US-East** (or closest to you)
5. Wait 1-2 minutes for cluster to be created
6. Click **"Connect"** button on your cluster
7. Click **"Generate Password"** to create a password
8. Copy the connection string - it looks like:
   ```
   mysql://<user>:<password>@<host>.aws.tidbcloud.com:4000/mains_eval?ssl={"rejectUnauthorized":true}
   ```
9. **Save this somewhere safe!** You'll need it later.

---

## Step 2: Create Cloud File Storage (Cloudflare R2 - FREE)

Cloudflare R2 gives you **10GB free storage** with no bandwidth charges.

1. Go to **https://dash.cloudflare.com**
2. Sign up for a free account
3. Click **"R2"** in the left sidebar
4. Click **"Create bucket"**
5. Name it: `mains-eval-uploads`
6. Click **"Create bucket"**
7. Click on your bucket name
8. Go to **"Settings"** tab
9. Scroll to **"Public Access"** → Click **"Allow Public Access"** → **"Save"**
10. Go to **"R2 API Tokens"** in left sidebar
11. Click **"Create API token"**
12. Name: `mains-eval-upload-token`
13. Permissions: **Object Read & Write**
14. Click **"Create API Token"**
15. **Copy and save:**
    - Access Key ID
    - Secret Access Key
16. Go back to your bucket → **"Settings"**
17. Copy the **"S3 API"** endpoint URL (looks like `https://<hash>.r2.cloudflarestorage.com`)
18. **Save all these values!**

---

## Step 3: Create Your Environment File

1. In your project folder, find the file named `.env.example`
2. Copy it and rename the copy to `.env`
3. Open `.env` in any text editor (Notepad works)
4. Fill in your values:

```env
# ── Application ──
APP_ID=mains-eval-app
APP_SECRET=your-super-secret-key-here-make-it-long-and-random

# ── Database (from Step 1) ──
DATABASE_URL=mysql://your-user:your-password@your-host.aws.tidbcloud.com:4000/mains_eval?ssl={"rejectUnauthorized":true}

# ── Kimi Auth (leave empty for now) ──
VITE_KIMI_AUTH_URL=
VITE_APP_ID=
KIMI_AUTH_URL=
KIMI_OPEN_URL=
OWNER_UNION_ID=

# ── Cloud Storage (from Step 2) ──
S3_ENDPOINT=https://your-account.r2.cloudflarestorage.com
S3_REGION=auto
S3_ACCESS_KEY_ID=your-access-key-id
S3_SECRET_ACCESS_KEY=your-secret-access-key
S3_BUCKET_NAME=mains-eval-uploads
S3_PUBLIC_URL=https://pub-your-hash.r2.dev

# ── Dev Mode ──
DEV_MODE=false
```

**Important:** 
- Replace ALL values that start with `your-...` with your actual values
- `APP_SECRET` should be a long random string (20+ characters)
- Keep this file secret - never share it online!

---

## Step 4: Deploy to Render (FREE Hosting)

Render hosts your website for free with automatic deployments.

1. Go to **https://render.com**
2. Sign up with GitHub (recommended) or email
3. On your computer, upload your project to GitHub:
   
   **Option A: Using GitHub Desktop (Easiest)**
   - Download GitHub Desktop: https://desktop.github.com
   - Click "File" → "Add local repository"
   - Select your project folder
   - Click "Publish repository"
   - Name it: `mains-eval`
   - Click "Publish repository"

   **Option B: Using Command Line**
   ```bash
   cd "C:\Users\conge\Downloads\Kimi_Agent_UPSC Handwritten Review Platform\app"
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   # Then follow GitHub instructions to push
   ```

4. Back on Render.com, click **"New +"** → **"Web Service"**
5. Connect your GitHub account
6. Find and select your `mains-eval` repository
7. Configure:
   - **Name:** `mains-eval`
   - **Runtime:** Docker
   - **Plan:** Free
8. Click **"Advanced"** to expand
9. Add Environment Variables (copy from your `.env` file):
   - Click **"Add Environment Variable"** for each line in `.env`
   - Key = the part before `=`
   - Value = the part after `=`
10. Click **"Create Web Service"**
11. Wait 5-10 minutes for deployment
12. You'll get a URL like: `https://mains-eval.onrender.com`

---

## Step 5: Set Up Database (First Time Only)

Once your app is deployed, you need to create the database tables:

1. Open **Render Dashboard** → Click your service
2. Click **"Shell"** tab (opens a terminal)
3. Run:
   ```bash
   npm run db:migrate
   ```
4. You should see: "migrations applied successfully!"

---

## Step 6: Test Your Live Website

1. Open your Render URL: `https://mains-eval.onrender.com`
2. You should see the login page
3. Since we haven't set up Kimi OAuth yet, use the **"Student"** or **"Evaluator"** button to enter
4. Try uploading a test answer sheet
5. Check that the image loads properly
6. Go to **"Admin Panel"** in sidebar to see all uploads

---

## 📊 Storage Capacity

With the free tiers:
- **Database (TiDB Cloud):** 5GB = ~50,000+ sheet records
- **File Storage (R2):** 10GB = ~500-1000 PDF/image files
- **Hosting (Render):** Unlimited visitors, sleeps after 15 min idle (wakes up in 30 seconds)

**Total Cost: $0/month**

---

## 🔐 Optional: Add Real Authentication (Kimi OAuth)

If you want real user login instead of the demo mode:

1. Go to **https://open.kimi.com**
2. Sign in with your Kimi account
3. Create a new application
4. Copy the **App ID** and **App Secret**
5. Update your Render environment variables:
   - `APP_ID` = your Kimi app ID
   - `APP_SECRET` = your Kimi app secret
   - `VITE_KIMI_AUTH_URL` = `https://auth.kimi.com`
   - `KIMI_AUTH_URL` = `https://auth.kimi.com`
   - `KIMI_OPEN_URL` = `https://open.kimi.com`
   - `OWNER_UNION_ID` = your Kimi union ID
6. Redeploy the app

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| "Cannot connect to database" | Check DATABASE_URL in Render env vars |
| "Upload fails" | Check S3_ values are correct |
| "Images don't show" | Make sure R2 bucket allows public access |
| "Site is slow first time" | Render free tier sleeps after idle - normal! |
| "Database migration fails" | Make sure TiDB cluster is active (not paused) |

---

## 🔄 Updating Your App Later

When you make changes to your code:
1. Save changes in your project folder
2. Use GitHub Desktop to commit and push
3. Render will automatically redeploy!

---

## 💾 Backup Your Data

**Database:**
- TiDB Cloud automatically backs up daily
- You can also export from the TiDB dashboard

**Files:**
- Cloudflare R2 keeps your files permanently
- Download all files anytime from the R2 dashboard

---

## 📞 Need Help?

- **Database issues:** https://discord.tidbcloud.com
- **Storage issues:** https://community.cloudflare.com
- **Hosting issues:** https://render.com/docs

---

## ✅ Checklist Before Going Live

- [ ] TiDB Cloud database created and running
- [ ] Cloudflare R2 bucket created with public access
- [ ] API token created and saved
- [ ] `.env` file created with all values
- [ ] Code uploaded to GitHub
- [ ] Render web service created
- [ ] Environment variables added to Render
- [ ] Database migrations run successfully
- [ ] Test upload works on live site
- [ ] Admin Panel shows uploaded sheets

**Your app is now live on the internet!** 🎉
