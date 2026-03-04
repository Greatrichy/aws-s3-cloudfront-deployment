# Richard Cobbinah - Professional Portfolio Website

## ✅ YOUR WEBSITE IS READY!

Complete portfolio website matching your design screenshots - ready for AWS S3 deployment!

### 📁 FILES INCLUDED:

1. **index.html** (14KB) - Main website structure
2. **styles.css** (13KB) - Professional styling matching your design
3. **script.js** (5.4KB) - Interactive features & animations

---

## 🎨 DESIGN FEATURES:

✅ **Hero Section** with gradient background (dark navy → blue)  
✅ **Professional layout** matching your uploaded design  
✅ **About Me** section with blue accent line  
✅ **Recent Projects** showcase with green accent lines  
✅ **Thank You/Contact** section  
✅ **Responsive design** (mobile, tablet, desktop)  
✅ **Smooth animations** and hover effects  
✅ **Professional typography** (Poppins font)  

**Color Scheme:**
- Dark Navy: `#1a2332`
- Blue Accent: `#4169E1`
- Green Accent: `#00ff88` (for projects)
- White text on dark backgrounds

---

## ⚠️ IMPORTANT: ADD YOUR PROFESSIONAL PHOTOS

The website has **3 placeholder sections** for your professional photos:

1. **Hero Section** (right side) - Your main professional headshot
2. **About Me Section** (left side) - Another professional photo
3. **Thank You Section** (left side) - Photo at whiteboard/planning session

### How to Add Photos:

**Option 1: Use Image Hosting (Recommended for S3)**
1. Upload your photos to a free image hosting service:
   - **Imgur**: https://imgur.com
   - **Cloudinary**: https://cloudinary.com
   - **Or your own S3 bucket**

2. Get the direct image URL (should end in .jpg, .png, etc.)

3. In `index.html`, find these sections and replace:

```html
<!-- Hero Section (around line 68) -->
<div class="hero-image">
    <!-- REPLACE THIS ENTIRE DIV WITH: -->
    <img src="YOUR_IMAGE_URL_HERE" alt="Richard Cobbinah" style="width: 100%; height: 100%; object-fit: cover;">
</div>

<!-- About Section (around line 96) -->
<div class="about-image">
    <!-- REPLACE THIS ENTIRE DIV WITH: -->
    <img src="YOUR_IMAGE_URL_HERE" alt="Richard Cobbinah" style="width: 100%; height: 100%; object-fit: cover;">
</div>

<!-- Thank You Section (around line 242) -->
<div class="thank-you-image">
    <!-- REPLACE THIS ENTIRE DIV WITH: -->
    <img src="YOUR_IMAGE_URL_HERE" alt="Planning session" style="width: 100%; height: 100%; object-fit: cover;">
</div>
```

**Option 2: Upload Photos to S3 (Advanced)**
1. Upload your photos to your S3 bucket
2. Make them publicly accessible
3. Use the S3 URL in the `src` attribute above

---

## 📝 CUSTOMIZE YOUR INFO:

Before uploading to S3, update these in **index.html**:

### 1. Email Address (appears 1 time):
- Line 248: `richard.cobbinah@example.com` → your real email

### 2. LinkedIn URL (appears 2 times):
- Line 49: Update LinkedIn URL
- Line 49: Verify it's your correct profile

### 3. GitHub URL (appears 2 times):
- Line 57: Update GitHub URL
- Make sure your GitHub username is correct

### 4. Download CV Link (line 128):
- Replace `#` with your CV download link (upload CV to S3 first)

### Quick Find & Replace:
Open `index.html` in any text editor:
- Press `Ctrl+H` (Windows) or `Cmd+H` (Mac)
- Find: `richard.cobbinah@example.com`
- Replace with: `your.real.email@gmail.com`

---

## 🚀 AWS S3 DEPLOYMENT STEPS:

### STEP 1: Create S3 Bucket
```
Bucket name: richardcobbinah-portfolio
Region: us-east-1 (or your choice)
Block Public Access: UNCHECK all boxes
```

### STEP 2: Upload Files
1. Upload `index.html`, `styles.css`, `script.js`
2. If using photos, upload them too

### STEP 3: Enable Static Website Hosting
```
Properties → Static website hosting → Enable
Index document: index.html
Error document: index.html
```

### STEP 4: Set Bucket Policy
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::richardcobbinah-portfolio/*"
        }
    ]
}
```
**Important:** Replace `richardcobbinah-portfolio` with your bucket name!

### STEP 5: Test Your Website
Get your URL from: Properties → Static website hosting → Bucket website endpoint

Example: `http://richardcobbinah-portfolio.s3-website-us-east-1.amazonaws.com`

---

## ☁️ CLOUDFRONT SETUP (Extra Challenge):

### STEP 1: Create Distribution
```
Origin domain: richardcobbinah-portfolio.s3-website-us-east-1.amazonaws.com
(Use the S3 WEBSITE endpoint, not the bucket domain!)

Protocol: HTTP only
Viewer protocol policy: Redirect HTTP to HTTPS
Default root object: index.html
```

### STEP 2: Wait for Deployment
- Takes 15-20 minutes
- Status will change from "Deploying" to "Enabled"

### STEP 3: Test CloudFront URL
Your CloudFront domain: `https://d1234abcd.cloudfront.net`

---

## 📸 SCREENSHOTS NEEDED FOR ASSIGNMENT:

Capture these for your GitHub documentation:

**S3 Screenshots:**
1. ✅ S3 bucket created
2. ✅ Files uploaded to bucket
3. ✅ Static website hosting enabled
4. ✅ Bucket policy configured
5. ✅ Website working (S3 URL)

**CloudFront Screenshots:**
6. ✅ CloudFront distribution created
7. ✅ Distribution showing "Enabled" status
8. ✅ Website working via CloudFront URL (with HTTPS)

**Website Screenshots:**
9. ✅ Hero section
10. ✅ About Me section
11. ✅ Projects section
12. ✅ Mobile view

---

## 🎯 WHAT MAKES THIS WEBSITE PROFESSIONAL:

✅ **Modern Design**: Clean, professional layout  
✅ **Responsive**: Works on all devices  
✅ **Fast Loading**: Optimized CSS & JS  
✅ **Smooth Animations**: Professional interactions  
✅ **SEO-Friendly**: Proper HTML structure  
✅ **Accessible**: Semantic HTML tags  
✅ **Cloud-Ready**: Built specifically for S3 hosting  

---

## 🔧 TROUBLESHOOTING:

**CSS not loading?**
- Check that `styles.css` is in the same folder as `index.html`
- Verify file names are lowercase
- Clear browser cache (Ctrl+Shift+R)

**Images not showing?**
- Make sure image URLs are correct
- Verify images are publicly accessible
- Check that images are in HTTPS if using CloudFront

**Links not working?**
- Update all `#` placeholders with real URLs
- Make sure external links have `http://` or `https://`

---

## 📋 SUBMISSION CHECKLIST:

Before submitting to M2SV Technologies:

- [ ] Added your professional photos
- [ ] Updated email address
- [ ] Updated LinkedIn URL
- [ ] Updated GitHub URL
- [ ] Tested website on S3
- [ ] Set up CloudFront (extra credit)
- [ ] Took all required screenshots
- [ ] Created GitHub repository with documentation
- [ ] Published LinkedIn reflection post
- [ ] Tagged M2SV Technologies on LinkedIn

---

## 🆘 NEED HELP?

**Common Questions:**

Q: How do I add my photos?
A: Upload to Imgur or S3, then replace the placeholder `<div>` sections with `<img>` tags

Q: Can I change the colors?
A: Yes! Edit the CSS variables at the top of `styles.css`

Q: How do I add more projects?
A: Copy one of the `.project-card` div blocks and modify the content

Q: Website not loading on S3?
A: Check Block Public Access is OFF and bucket policy is saved

---

## 📊 COMPARISON TABLE (for your docs):

| Feature | S3 Static Hosting | S3 + CloudFront |
|---------|-------------------|-----------------|
| URL | http://... | https://... |
| Security | HTTP only | HTTPS (secure) |
| Speed | Single region | Global CDN |
| Cost | ~$0.50/month | First 1TB free |

---

## 🎓 LEARNING OUTCOMES (for LinkedIn post):

Mention that you learned:
- ✅ S3 static website hosting configuration
- ✅ Bucket policy management for public access
- ✅ CloudFront CDN setup and distribution
- ✅ HTTPS implementation for web security
- ✅ Professional web design principles
- ✅ Responsive design for multiple devices

---

**Created:** March 4, 2026  
**For:** M2SV Technologies Assignment 2  
**Student:** Richard Cobbinah  
**Version:** 1.0 - Production Ready

---

**YOU'RE 95% DONE! Just add your photos and deploy! 🚀**