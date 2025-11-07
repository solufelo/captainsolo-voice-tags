# Export Instructions — CaptainSolo Voice Tags Portfolio

**Final outputs needed for different use cases**

---

## 📦 Required Exports

### 1. **Print-Ready PDF (High-Quality)**
Use this for: Professional printing, high-quality client sends, archival

**Settings:**
- Resolution: **300 DPI**
- Color Mode: **CMYK** (if printing) or **RGB** (if digital archival)
- Bleed: **0.125"** on all sides (if sending to printer)
- Font Embedding: **Embed all fonts**
- Compression: **None** or **Lossless**
- Target File Size: <10MB (acceptable for print)

**Filename:** `CaptainSolo_VoiceTags_Portfolio_PRINT.pdf`

---

### 2. **Web-Optimized PDF (Fast-Loading)**
Use this for: Fiverr gig uploads, email attachments, website downloads

**Settings:**
- Resolution: **150 DPI** (reduces file size without visible quality loss on screens)
- Color Mode: **RGB**
- Compression: **Medium to High** (for images/photos)
- Font Embedding: **Embed all fonts** (subset if possible)
- Target File Size: **<5MB** (loads quickly, email-friendly)

**Optimization Tips:**
- Compress images before placing in design
- Reduce quality of background photos slightly
- Remove unnecessary metadata

**Filename:** `CaptainSolo_VoiceTags_Portfolio_WEB.pdf`

---

### 3. **PNG Preview Thumbnail (For Fiverr)**
Use this for: Fiverr gig gallery image, portfolio preview

**Settings:**
- Format: **PNG** (supports transparency if needed)
- Size: **1200px × 675px** (Fiverr recommended size)
- Resolution: **72 DPI** (web standard)
- Source: Crop of **Page 1 (Cover/Hero)** showing headline + mic image

**Filename:** `CaptainSolo_VoiceTags_Thumbnail.png`

---

### 4. **Social Media Preview (Square)**
Use this for: Instagram posts, Twitter/X previews, Facebook shares

**Settings:**
- Format: **PNG** or **JPG**
- Size: **1080px × 1080px** (Instagram square)
- Resolution: **72 DPI**
- Source: Square crop of Page 1, centered on headline

**Filename:** `CaptainSolo_VoiceTags_IG_Preview.png`

---

### 5. **Social Media Preview (Story)**
Use this for: Instagram Stories, TikTok previews, vertical content

**Settings:**
- Format: **PNG** or **JPG**
- Size: **1080px × 1920px** (9:16 ratio)
- Resolution: **72 DPI**
- Source: Full Page 1 (hero), formatted for vertical viewing

**Filename:** `CaptainSolo_VoiceTags_Story_Preview.png`

---

## 🔗 Hyperlinks & Interactivity

### Clickable Elements to Configure

**1. QR Code (Page 1 & Page 3)**
- **Link to:** SoundCloud playlist or Google Drive folder with demo audio files
- **URL Example:** `https://soundcloud.com/captainsolo/sets/voice-tag-demos`
- **Alternative:** `https://drive.google.com/drive/folders/[YOUR_FOLDER_ID]?usp=sharing`
- **Ensure:** QR code is functional when scanned (test before publishing)

**2. "Order Now" Button (Page 5)**
- **Link to:** Your primary Fiverr gig URL
- **URL Example:** `https://www.fiverr.com/captainsolo/professional-producer-tag-voice`
- **Button Text:** "Order Now" or "Book Now"

**3. Email Address (Page 5 or Footer)**
- **Link to:** `mailto:solomonolufelo@outlook.com`
- Makes email clickable (opens user's email client)

**4. Portfolio Link (Page 5 or Footer)**
- **Link to:** `https://instagram.com/caaptainsolo`
- OR custom website: `https://captainsolo.ca/voice-tags`

---

## 🛠️ Tool-Specific Export Guides

### If Using **Figma:**

1. Select all pages/frames
2. **File → Export**
3. Choose format:
   - For print: **PDF** (300 DPI equivalent = scale 3x before export)
   - For web: **PDF** (150 DPI equivalent = scale 1.5x before export)
4. For PNG thumbnails:
   - Select Page 1 frame
   - **Export → PNG → 2x scale** (for retina displays)
5. Add hyperlinks:
   - Select QR code → Right panel → Prototype → Add link
   - Select button → Right panel → Prototype → Add link → Open URL

**Export Checklist:**
- [ ] Export at correct scale for DPI
- [ ] All layers visible before export
- [ ] Fonts are outlined (Type → Outline Stroke) OR embedded
- [ ] Links are clickable (test in exported PDF)

---

### If Using **Canva Pro:**

1. Download options available in top-right corner
2. **For Print PDF:**
   - Click Download → PDF Print → Download
3. **For Web PDF:**
   - Click Download → PDF Standard → Download
   - If file is too large: use "Compress PDF" tool after download
4. **For PNG Thumbnail:**
   - Select Page 1 only
   - Click Download → PNG → Transparent background OFF → Download
   - Resize to 1200×675px if needed (use Canva resize or external tool)
5. Add hyperlinks:
   - Select QR code or button → Link icon in toolbar → Paste URL → Apply

**Export Checklist:**
- [ ] All elements are unlocked before export
- [ ] Correct page selection (all pages vs. single page)
- [ ] Links are configured before download

---

### If Using **Cursor AI + Code:**

If generating PDF from markdown/HTML using Cursor:

1. Use a PDF generation library:
   - **Puppeteer** (Node.js) — renders HTML to PDF
   - **Paged.js** — print-quality CSS to PDF
   - **WeasyPrint** (Python) — markdown/HTML to styled PDF

2. Configure PDF settings in code:

```javascript
// Example: Puppeteer (Node.js)
const puppeteer = require('puppeteer');

(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  
  await page.goto('file:///path/to/your/html-version.html', {
    waitUntil: 'networkidle0'
  });
  
  // HIGH-QUALITY PRINT PDF
  await page.pdf({
    path: 'CaptainSolo_VoiceTags_Portfolio_PRINT.pdf',
    format: 'Letter',
    printBackground: true,
    margin: { top: '0', right: '0', bottom: '0', left: '0' },
    preferCSSPageSize: true
  });
  
  // WEB-OPTIMIZED PDF (lower quality images)
  await page.pdf({
    path: 'CaptainSolo_VoiceTags_Portfolio_WEB.pdf',
    format: 'Letter',
    printBackground: true,
    margin: { top: '0', right: '0', bottom: '0', left: '0' },
    preferCSSPageSize: true,
    scale: 0.8 // Slightly reduces file size
  });
  
  await browser.close();
})();
```

3. For PNG thumbnails:

```javascript
// Screenshot Page 1 for thumbnail
await page.goto('file:///path/to/page1.html');
await page.setViewport({ width: 1200, height: 675 });
await page.screenshot({
  path: 'CaptainSolo_VoiceTags_Thumbnail.png',
  fullPage: false
});
```

**Export Checklist:**
- [ ] HTML includes all CSS styling (background colors, fonts)
- [ ] Fonts are web-safe or loaded via Google Fonts / local files
- [ ] Images are optimized before rendering to PDF
- [ ] Links use `<a href="URL">` tags with full URLs

---

### If Using **Adobe InDesign:**

1. **File → Export**
2. Choose **Adobe PDF (Print)** or **Adobe PDF (Interactive)**
3. PDF preset:
   - For print: **High Quality Print** or **Press Quality**
   - For web: **Smallest File Size** (then manually adjust quality)
4. Under **Compression** tab:
   - Print: 300 DPI, lossless compression
   - Web: 150 DPI, medium JPEG compression
5. Under **Marks and Bleeds** tab:
   - Add **0.125" bleed** if sending to printer
6. Under **Advanced** tab:
   - **Embed all fonts** (subset when possible)
7. Under **Hyperlinks** panel (Window → Interactive → Hyperlinks):
   - Add hyperlinks to QR code and buttons
   - Test in exported PDF before publishing

**Export Checklist:**
- [ ] All linked images are placed (not missing)
- [ ] All fonts are embedded or outlined
- [ ] Hyperlinks are active in exported PDF
- [ ] Exported at correct page size (Letter or A4)

---

## 📊 File Size Optimization Tips

If your PDF is too large (>5MB for web version):

### 1. Compress Images Before Placing
- Use **TinyPNG.com** or **Squoosh.app** to compress PNG/JPG images
- Aim for <500KB per image
- Use JPEG format for photos (not PNG unless transparency needed)

### 2. Reduce Image Resolution in Design
- Background images: 150 DPI is sufficient for web viewing
- Small icons: Can be 72 DPI if vector not available

### 3. Use PDF Compression Tool After Export
- **Smallpdf.com** — free online PDF compressor
- **Adobe Acrobat Pro** — built-in "Reduce File Size" feature
- **Preview (Mac)** — Export → Quartz Filter → Reduce File Size

### 4. Convert Large Images to Grayscale (If Dark Theme)
- Since background is dark, consider making photos grayscale (less color data = smaller file)

---

## ✅ Pre-Publishing Checklist

Before uploading to Fiverr or sending to clients:

### Functionality
- [ ] QR code scans correctly and opens demo playlist
- [ ] "Order Now" button links to correct Fiverr gig
- [ ] Email link opens email client (if clickable)
- [ ] All internal links work (e.g., table of contents if added)

### Content Accuracy
- [ ] No spelling or grammar errors
- [ ] All prices are correct (USD and CAD)
- [ ] Contact information is up-to-date (email, Instagram, Fiverr)
- [ ] Review count is accurate ("500+ clients served")

### Design Quality
- [ ] All text is readable (no pixelation, sufficient contrast)
- [ ] Images are high-quality (no blurriness at 100% zoom)
- [ ] Consistent font usage across all pages
- [ ] Colors match design brief (gold or purple accent)

### File Management
- [ ] File named correctly: `CaptainSolo_VoiceTags_Portfolio_WEB.pdf`
- [ ] Print version saved separately if needed
- [ ] PNG thumbnail created and saved (1200×675px)
- [ ] Social previews created (square and story formats)

### Testing
- [ ] Test PDF on desktop (Windows + Mac if possible)
- [ ] Test PDF on mobile (iOS + Android if possible)
- [ ] Test file size loads quickly (<5MB for web version)
- [ ] Test in Fiverr gig gallery (does thumbnail look good?)

---

## 📤 Where to Upload / Host

### 1. **Fiverr Gig Gallery**
- Upload **web-optimized PDF** as downloadable attachment in gig description
- Upload **PNG thumbnail** (1200×675) as gig gallery image
- Maximum 3 PDF uploads per gig (use wisely)

### 2. **Google Drive (For Shareable Link)**
- Upload **web-optimized PDF**
- Right-click → Share → Anyone with the link can view
- Copy link and use in messages: "Here's my full portfolio: [link]"

### 3. **Personal Website (If Applicable)**
- Embed PDF using `<embed>` or `<iframe>` tag
- Provide direct download link
- Example: `captainsolo.ca/voice-tags/portfolio.pdf`

### 4. **Instagram Bio Link (Linktree / Beacons)**
- Add link to PDF hosted on Google Drive or website
- Button text: "📄 Voice Tag Portfolio"

---

## 🔄 Update Schedule

**Every 2-4 Weeks:**
- Refresh social proof (update review count if new testimonials)
- Rotate audio demo samples (keep fresh)
- Update seasonal cover design (e.g., holiday theme in December)

**When Prices Change:**
- Update pricing on Page 4
- Re-export and replace all versions

**When Adding New Services:**
- Add new package tier or upsell option
- Update FAQ if needed

---

## 💾 Backup & Version Control

**Save Multiple Versions:**
- `CaptainSolo_VoiceTags_Portfolio_v1.0_PRINT.pdf`
- `CaptainSolo_VoiceTags_Portfolio_v1.0_WEB.pdf`
- Increment version number (v1.1, v1.2) when making significant changes

**Keep Source Files:**
- Save Figma/Canva/InDesign project file separately
- Keep all original images uncompressed
- Store in `/home/solom/Projects/Captainsolo/voice-tags/portfolio/source-files/`

---

**Your portfolio is now export-ready. Follow these steps and you'll have professional, high-converting marketing materials ready to deploy across all platforms.**

