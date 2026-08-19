# S-Wave Sport Co., Ltd. — Official Website

> Professional B2B website for water sports equipment OEM/ODM manufacturing.  
> Built with pure HTML/CSS/JS — zero dependencies, fast, SEO-friendly.

## 🌐 Live Site
- **Domain**: swavesport.com (pending DNS configuration)
- **Hosting**: GitHub Pages + Cloudflare CDN
- **Forms**: Netlify Forms (inquiry submissions → email)

## 📁 Project Structure
```
S-Wave-website/
├── index.html              # Homepage (Hero + Products + Factory + Certs + Inquiry)
├── products.html           # 4 product categories with detailed specs
├── about.html              # Factory introduction & capabilities
├── certifications.html     # CE/ROHS/BSCI/Walmart certifications
├── blog.html               # Industry insights (SEO content area)
├── contact.html            # Contact page with inquiry form
├── sitemap.xml             # SEO sitemap
├── robots.txt              # Search engine directives
├── _headers                # Netlify security headers & caching
├── _redirects              # Netlify redirects
├── css/
│   └── style.css           # Full responsive stylesheet (~800 lines)
├── js/
│   └── main.js             # Navigation, forms, scroll animations
├── images/                 # Product/factory photos (TO BE ADDED)
├── products/               # Product detail images (TO BE ADDED)
├── certificates/           # Certificate PDF scans (TO BE ADDED)
└── blog/                   # Blog post images (TO BE ADDED)
```

## 🚀 Deployment Steps

### 1. GitHub Repository
```bash
cd S-Wave-website
git init
git add .
git commit -m "Initial commit: S-Wave sport B2B website v1.0"
git branch -M main
git remote add origin https://github.com/[USERNAME]/S-Wave-website.git
git push -u origin main
```

### 2. GitHub Pages
1. Go to repository **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **root**
4. Save — site will be live at `https://[USERNAME].github.io/S-Wave-website/`

### 3. Netlify Forms Setup
1. Sign up at [netlify.com](https://netlify.com) (free tier)
2. **Add new site → Import from Git** → select the GitHub repo
3. Build settings: leave blank (no build step needed)
4. Publish directory: `/` (root)
5. Deploy — forms with `data-netlify="true"` will be automatically detected
6. Go to **Site settings → Forms → Form notifications** → add email notification to `zbobo1294@gmail.com`

### 4. Domain Registration
1. Register `swavesport.com` via Cloudflare Registrar (~$10/year) or Namecheap
2. In Cloudflare DNS:
   - Add **CNAME** record: `www` → `[USERNAME].github.io`
   - Add **A** record: `@` → `185.199.108.153` (GitHub Pages IP)
   - Add **A** records: `@` → `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. In GitHub repo **Settings → Pages**:
   - Custom domain: `www.swavesport.com`
   - Check **Enforce HTTPS**

### 5. Cloudflare Configuration
- **SSL/TLS**: Full (strict)
- **Speed → Optimization**: Auto Minify (HTML/CSS/JS), Brotli
- **Caching**: Standard caching level
- **Security**: Always use HTTPS, DDoS protection (automatic)

### 6. Google Search Console
1. Go to [search.google.com/search-console](https://search.google.com/search-console)
2. Add property: `https://www.swavesport.com`
3. Verify via DNS TXT record (add to Cloudflare)
4. Submit `sitemap.xml`: `https://www.swavesport.com/sitemap.xml`
5. Google will index within 24–48 hours

## 📝 Content Updates

### Adding Product Photos
1. Replace placeholder divs with actual `<img>` tags:
   ```html
   <img src="images/swim-goggles-01.jpg" alt="Competition swim goggles with anti-fog lens" loading="lazy">
   ```
2. Recommended image specs:
   - Product photos: 800×600px, JPEG, <100KB
   - Hero image: 1920×800px, JPEG, <200KB
   - Certificate images: 600×800px, PNG or PDF link
3. Always add descriptive `alt` text for SEO

### Adding Certificate PDFs
1. Place PDF files in `certificates/` directory
2. Add download links:
   ```html
   <a href="certificates/CE-certificate.pdf" target="_blank">View CE Certificate (PDF)</a>
   ```

### Blog Posts
Create individual HTML files in `blog/` directory (e.g., `blog/how-to-choose-swim-goggles.html`) and add cards to `blog.html`.

## 🔧 Technical Stack
- **Frontend**: Pure HTML5 + CSS3 + Vanilla JS (no framework)
- **Hosting**: GitHub Pages (free)
- **CDN/SSL**: Cloudflare (free)
- **Forms**: Netlify Forms (free, 100 submissions/month)
- **SEO**: Schema.org JSON-LD, Open Graph, sitemap.xml, robots.txt
- **Total Cost**: ~$10/year (domain only)

## ✅ Pre-Launch Checklist
- [ ] Register domain swavesport.com
- [ ] Push code to GitHub repository
- [ ] Enable GitHub Pages
- [ ] Deploy to Netlify for form handling
- [ ] Configure Cloudflare DNS + SSL
- [ ] Add actual factory photos
- [ ] Add product images (5–10 per category)
- [ ] Upload certificate PDFs
- [ ] Set form notification email
- [ ] Test inquiry form submission
- [ ] Verify mobile responsiveness
- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Analytics (optional)
- [ ] Test all links and forms

## 📞 Contact
- Email: zbobo1294@gmail.com
- WhatsApp: +86 139-7460-1294
- © 2026 S-Wave Sport Co., Ltd.
