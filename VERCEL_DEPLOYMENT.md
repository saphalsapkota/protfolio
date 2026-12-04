# 🚀 Vercel Deployment Guide
## Deploy to saphalsapkota1.com.np

Complete guide to deploy your portfolio on Vercel with custom domain.

---

## 📋 Step 1: Create Vercel Account

1. Go to: https://vercel.com/signup
2. Click **"Continue with GitHub"**
3. Authorize Vercel to access your GitHub account
4. Complete registration

---

## 📋 Step 2: Import Your GitHub Repository

### Option A: Using Vercel Dashboard (Recommended)

1. Go to: https://vercel.com/new
2. Click **"Import Git Repository"**
3. Find and select: `saphalsapkota/protfolio`
4. Click **"Import"**
5. **Project Settings:**
   - Framework Preset: `Other` (leave as default)
   - Build Command: (leave empty)
   - Output Directory: (leave empty)
   - Install Command: (leave empty)
6. Click **"Deploy"**

### Option B: Using Vercel CLI

```bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login

# Deploy from your project directory
cd C:\Users\eSewa\Desktop\protfolio
vercel

# Follow the prompts:
# - Set up and deploy? Yes
# - Which scope? Your account
# - Link to existing project? No
# - Project name? protfolio
# - Directory? ./
# - Override settings? No

# Deploy to production
vercel --prod
```

---

## 📋 Step 3: Configure Custom Domain

After deployment:

1. Go to your project dashboard: https://vercel.com/dashboard
2. Click on your **"protfolio"** project
3. Go to **"Settings"** → **"Domains"**
4. Click **"Add Domain"**
5. Enter: `saphalsapkota1.com.np`
6. Click **"Add"**

Vercel will show you DNS records to add.

---

## 📋 Step 4: Configure DNS Records

Go to your domain registrar (where you bought saphalsapkota1.com.np) and add:

### For Root Domain (saphalsapkota1.com.np):

**Option 1: A Record (Recommended)**
```
Type: A
Name: @
Value: 76.76.21.21
TTL: 3600
```

**Option 2: CNAME Record**
```
Type: CNAME
Name: @
Value: cname.vercel-dns.com
TTL: 3600
```

### For WWW Subdomain:
```
Type: CNAME
Name: www
Value: cname.vercel-dns.com
TTL: 3600
```

**Note:** Vercel will show you the exact DNS records in the dashboard. Use those values!

---

## 📋 Step 5: Add WWW Redirect (Optional)

In Vercel dashboard:
1. Go to **Settings** → **Domains**
2. Add: `www.saphalsapkota1.com.np`
3. Set it to redirect to `saphalsapkota1.com.np`

---

## ⏱️ Step 6: Wait for DNS Propagation

- DNS changes take **10 minutes to 48 hours**
- Usually **1-2 hours** for .np domains
- Vercel will automatically provision SSL certificate
- Check status in Vercel dashboard

---

## ✅ Step 7: Verify Deployment

Once DNS propagates:

1. ✅ Visit: https://saphalsapkota1.com.np
2. ✅ Check SSL certificate (🔒 lock icon in browser)
3. ✅ Test all pages and features
4. ✅ Check mobile responsiveness

---

## 🔄 Future Updates (Super Easy!)

Vercel automatically deploys when you push to GitHub:

```bash
# Make changes to your files
# Then commit and push:
git add .
git commit -m "Update portfolio content"
git push origin main

# Vercel automatically detects and deploys! 🎉
# Check deployment: https://vercel.com/dashboard
```

**That's it!** No manual deployment needed. Every push = auto-deployment.

---

## 🌟 Vercel Benefits for Your Portfolio

✅ **Automatic Deployments** - Push to GitHub → Auto-deploy  
✅ **Preview URLs** - Test changes before going live  
✅ **Instant Rollbacks** - Revert to previous versions  
✅ **Analytics** - See visitor statistics  
✅ **Performance** - Lightning-fast CDN globally  
✅ **Free SSL** - Automatic HTTPS certificates  
✅ **Zero Configuration** - Works out of the box  

---

## 📊 Vercel Dashboard URLs

After setup, bookmark these:

- **Project Dashboard**: https://vercel.com/[username]/protfolio
- **Deployments**: See all versions and history
- **Analytics**: View traffic and performance
- **Settings**: Manage domains and configurations

---

## 🆘 Troubleshooting

### Domain not connecting:
1. Check DNS records match Vercel's requirements exactly
2. Wait for DNS propagation (use https://dnschecker.org/)
3. In Vercel, remove and re-add domain

### Deployment failed:
1. Check Vercel dashboard for error messages
2. Ensure all files are committed to GitHub
3. Try manual deploy from dashboard

### SSL not working:
1. Wait 10-15 minutes after DNS propagates
2. Vercel auto-provisions SSL (no action needed)
3. Check domain settings in Vercel dashboard

---

## 💡 Pro Tips

1. **Enable Analytics** in Vercel dashboard to track visitors
2. **Set up notifications** for deployment status
3. **Use environment variables** if needed later
4. **Preview deployments** test changes before merging
5. **Custom error pages** can be added later

---

## 🎯 Expected Timeline

- **Now**: Create Vercel account (2 min)
- **Now**: Import GitHub repo (2 min)
- **Now**: Add custom domain (2 min)
- **Now**: Configure DNS (5 min)
- **1-2 hours**: DNS propagation
- **Automatic**: SSL certificate provisioned
- **Result**: Live at https://saphalsapkota1.com.np 🎉

---

## 📱 Mobile App

Download Vercel mobile app to:
- Monitor deployments on the go
- Get push notifications
- Check analytics
- View logs

Available on iOS and Android.

---

Your portfolio will be live with automatic deployments! Any future updates you push to GitHub will automatically deploy to your live site. 🚀
