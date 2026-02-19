# DayOneCloud Static Site

Static HTML pages for dayonecloud.app domain.

## Pages

- **index.html** - Homepage with app info and download badges
- **privacy.html** - Privacy Policy (required for Play Store/App Store)
- **terms.html** - Terms of Service (required for Play Store/App Store)
- **support.html** - Support/FAQ page

## Deployment

These pages are deployed to **Cloudflare Pages** at https://dayonecloud.app

### Deploy to Cloudflare Pages

1. **Push to GitHub** (if not already)
   ```bash
   git add public/
   git commit -m "Add static pages for dayonecloud.app"
   git push
   ```

2. **Create Cloudflare Pages Project**:
   - Go to Cloudflare Dashboard → Pages
   - Click "Create a project"
   - Connect to GitHub
   - Select this repository
   - Configure build settings:
     - **Build command:** Leave empty (static files only)
     - **Build output directory:** `public`
   - Click "Save and Deploy"

3. **Add Custom Domain**:
   - Once deployed, go to project → Custom domains
   - Click "Set up a custom domain"
   - Enter: `dayonecloud.app`
   - Cloudflare will automatically configure DNS
   - SSL certificate is automatically provisioned (required for .app domains)

4. **Add www subdomain** (optional):
   - Add `www.dayonecloud.app`
   - Set up redirect from www → apex domain

## URLs Required for Store Submission

- **Privacy Policy:** https://dayonecloud.app/privacy
- **Terms of Service:** https://dayonecloud.app/terms
- **Support:** https://dayonecloud.app/support

## Local Testing

Open any HTML file directly in your browser, or use a simple HTTP server:

```bash
# Using Python
cd public
python3 -m http.server 8000

# Using Node.js (with npx)
cd public
npx http-server -p 8000

# Then visit http://localhost:8000
```

## Updating Content

1. Edit HTML files in `/public` directory
2. Test locally
3. Commit and push to GitHub
4. Cloudflare Pages automatically redeploys (takes ~1 minute)

## Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Clean, professional design
- ✅ Brand colors (blue gradient + orange/gold accents)
- ✅ Automatic SSL (required for .app domains)
- ✅ Fast CDN delivery via Cloudflare
- ✅ Zero cost (Cloudflare Pages free tier)

## Brand Colors

- **Primary:** #f97316 (Sunrise Orange)
- **Secondary:** #fbbf24 (Golden)
- **Background:** #0a1628 to #1e3a8a (Deep blue gradient)
- **Text:** #f8fafc (Cloud white)

---

**Ready for Play Store submission!** 🚀
