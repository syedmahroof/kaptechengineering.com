# 🚀 Quick Start Guide

## Essential Customizations (5 Minutes)

### 1. Update Contact Information

**WhatsApp Number** (Replace in ALL 5 HTML files):
```
Find: https://wa.me/91XXXXXXXXXX
Replace with: https://wa.me/91YOUR_ACTUAL_NUMBER
```

**Email Addresses** (Replace in ALL 5 HTML files):
```
Find: info@kaptechsolutions.com
Replace with: your-email@yourdomain.com
```

**Phone Numbers** (Replace in ALL 5 HTML files):
```
Find: +91-XXXXXXXXXX
Replace with: +91-YOUR-PHONE-NUMBER
```

**Physical Address** (Replace in ALL 5 HTML files):
```
Find: Your Address Here
Replace with: Your Complete Address
```

---

## 2. Color Customization

**File:** `/css/style.css` (Lines 6-9)

### Current Colors:
- Primary: `#1aade4` (Light Blue)
- Secondary: `#155ea9` (Dark Blue)

### To Change:
```css
--primary-color: #1aade4;        /* Your brand color */
--secondary-color: #155ea9;       /* Darker shade */
--gradient-primary: linear-gradient(135deg, #1aade4 0%, #155ea9 100%);
```

---

## 3. Add Products

**File:** `/products.json`

### Add New Product:
```json
{
  "id": 11,
  "name": "Your Product Name",
  "category": "Category Name",
  "image": "assets/images/your-image.jpeg",
  "dimension": "Dimensions here",
  "thickness": "Thickness options",
  "finishing": "GI/HDG/Powder Coated",
  "application": "Use cases",
  "brand": "BTS",
  "description": "Detailed SEO-friendly description"
}
```

---

## 4. Integrate Google Maps

**File:** `/contact.html` (Line ~150)

Replace:
```html
<p>Google Maps will be integrated here</p>
```

With:
```html
<iframe 
  src="YOUR_GOOGLE_MAPS_EMBED_URL" 
  width="100%" 
  height="400" 
  style="border:0; border-radius: 10px;" 
  allowfullscreen="" 
  loading="lazy">
</iframe>
```

**Get embed URL:**
1. Go to Google Maps
2. Search your address
3. Click "Share" → "Embed a map"
4. Copy the iframe src URL

---

## 5. Social Media Links

**Update in ALL 5 HTML files** (Footer section):

```html
<a href="https://facebook.com/yourpage">f</a>
<a href="https://twitter.com/yourhandle">𝕏</a>
<a href="https://linkedin.com/company/yourcompany">in</a>
<a href="https://instagram.com/yourhandle">📷</a>
```

---

## Quick Deployment

### Option 1: cPanel/FTP
1. Login to your hosting
2. Navigate to `public_html/`
3. Upload ALL files and folders
4. Done! Visit yourdomain.com

### Option 2: GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin YOUR_REPO_URL
git push -u origin main
```
Then enable GitHub Pages in repo settings.

### Option 3: Netlify/Vercel
1. Drag and drop the `rh` folder
2. Deploy automatically
3. Configure custom domain

---

## Testing Checklist

- [ ] All pages load correctly
- [ ] WhatsApp button works on all pages
- [ ] Contact form submits (if backend configured)
- [ ] Product details pages work
- [ ] Responsive on mobile/tablet
- [ ] All images load
- [ ] Social media links work
- [ ] Google Maps displays

---

## File Structure Quick Reference

```
rh/
├── index.html              # Home page
├── about.html              # About us
├── products.html           # Products listing
├── product_details.html    # Product details (dynamic)
├── contact.html            # Contact page
├── products.json           # Product database
├── css/style.css          # All styles
├── js/script.js           # All functionality
├── LOGO-03.png            # Company logo
└── assets/images/         # Product images
```

---

## Common Tasks

### Change Logo
Replace `/LOGO-03.png` with your logo (keep same filename or update in all HTML files)

### Add New Page
1. Copy `about.html`
2. Rename and edit content
3. Add link in navigation (all 5 HTML files)

### Change Fonts
Edit `css/style.css` line 2:
```css
@import url('https://fonts.googleapis.com/css2?family=YOUR_FONT');
```

### Modify Hero Text
Edit respective HTML file's hero section:
```html
<section class="hero">
  <h1>Your Headline</h1>
  <p>Your Subheadline</p>
</section>
```

---

## SEO Optimization Tips

1. **Update Meta Descriptions** - Each page's `<meta name="description">` tag
2. **Add Keywords** - Each page's `<meta name="keywords">` tag
3. **Unique Titles** - Each page's `<title>` tag
4. **Alt Text** - All images need descriptive alt text
5. **Google Analytics** - Add tracking code before `</head>`

---

## Support & Resources

### Documentation
- `README.md` - Complete guide
- `IMPLEMENTATION_SUMMARY.md` - Detailed features

### Local Testing
```bash
python3 -m http.server 8000
# Visit: http://localhost:8000
```

### Troubleshooting
- **Products not loading?** Check console for errors, ensure running on server
- **Images not showing?** Verify paths in products.json
- **WhatsApp not working?** Update number in all 5 HTML files

---

## Performance Tips

1. **Compress Images** - Use TinyPNG before uploading
2. **Enable Gzip** - Configure in .htaccess
3. **Browser Caching** - Add cache headers
4. **CDN** - Use Cloudflare for faster delivery

---

## Next Steps

1. ✅ Customize contact information
2. ✅ Add real products to JSON
3. ✅ Integrate Google Maps
4. ✅ Add social media links
5. ✅ Upload to hosting
6. ✅ Test all functionality
7. ✅ Submit to Google Search Console
8. ✅ Set up Google Analytics

---

**Need Help?** Check `IMPLEMENTATION_SUMMARY.md` for detailed documentation.

**Ready to Launch!** 🚀

