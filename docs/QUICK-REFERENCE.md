# 📋 Quick Reference Guide

Fast lookup for common tasks and important information.

---

## 🚀 Quick Start

**To view the site:**
1. Open `index.html` in any web browser
2. Use navigation menu or scroll through sections
3. Play word search puzzle (find 15 mango-related words)

---

## 📂 File Quick Reference

| File | Purpose | Key Info |
|------|---------|----------|
| `index.html` | Main HTML file | 2,500+ lines with comprehensive comments |
| `README.md` | Project overview | Features, structure, customization tips |
| `docs/STRUCTURE.md` | Section breakdown | All 14 sections explained in detail |
| `docs/CSS-GUIDE.md` | Styling reference | Colors, fonts, animations, layouts |

---

## 🎨 Key Colors (Quick Copy)

```css
/* Primary Colors */
--mango: #F5A623;              /* Orange accent */
--mango-light: #FFF4E0;        /* Light peach */
--mango-dark: #C07D0E;         /* Dark orange */

/* Secondary */
--green: #3B6D11;              /* Dark green */
--green-light: #EAF3DE;        /* Light green */

/* Neutrals */
--text: #1a1a1a;               /* Dark text */
--text-muted: #6b6b6b;         /* Gray text */
--border: #e8e3d8;             /* Beige border */
--bg: #FDFAF4;                 /* Off-white background */
--white: #ffffff;              /* Pure white */
```

---

## 📝 HTML Section IDs (For Navigation)

```
#hero-section      ← Hero with animations
#about             ← Interesting facts
#history           ← Timeline (4,000+ years)
#cultures          ← India, Mexico, Thailand, Philippines
#canada            ← Canada section
#recipe            ← Mango Sticky Rice recipe
#video             ← Video placeholder
#safety            ← Food safety tips
#activity          ← Word search puzzle
#references        ← Academic sources
```

---

## 🔍 Finding Code in HTML File

### Comments Structure

Each major section has this format:
```html
<!-- ====================================================
     SECTION NAME
     ==================================================== -->
```

### CSS Classes

**Navigation**: `.nav-logo`, `.nav-links`  
**Hero**: `.hero`, `.hero-inner`, `.hero-shape`, `.badge`  
**Cards**: `.fact-card`, `.culture-card`, `.safety-card`  
**Grids**: `.facts-grid`, `.cultures-grid`, `.img-grid`  
**Timeline**: `.timeline`, `.timeline-item`, `.timeline-dot`  
**Recipe**: `.ingredient-card`, `.step-item`, `.step-num`  
**Word Search**: `.ws-cell`, `.ws-word`, `.ws-grid`  

### JavaScript Functions

**Word Search**:
- `buildWS()` - Create new puzzle
- `renderGrid()` - Display cells
- `clickCell()` - Handle selection
- `resetWS()` - Reset puzzle

**Hero Animation**:
- `updateHeroClip()` - Scroll reveal effect

---

## ✏️ Common Edits

### 1. Change Color Scheme

Find this line (around line 50):
```css
:root {
  --mango: #F5A623;  /* Change this */
```

All elements will automatically update!

### 2. Add Photos to Gallery

Find gallery section (around line 550):
```html
<div class="img-box">🥭<span>Fresh Mango</span></div>
```

Replace with:
```html
<img src="path/to/your/image.jpg" alt="Fresh Mango">
```

### 3. Embed YouTube Video

Find video placeholder (around line 900):
```html
<div class="video-placeholder">
  <div class="icon">🎬</div>
```

Replace with:
```html
<iframe width="100%" height="500" 
  src="https://www.youtube.com/embed/YOUR_VIDEO_ID">
</iframe>
```

### 4. Update References

Find references section (around line 1050):
```html
<li>Britannica. (2025). <em>Mango.</em>...
```

Update the author, year, and URL as needed.

---

## 🎯 14 Main Sections

1. **Navigation** - Links to all sections
2. **Hero** - Title, stats, animations
3. **Facts** - 4 interesting facts about mangoes
4. **What is a Mango** - Definition, uses, challenges
5. **History** - 4,000+ year timeline
6. **Gallery** - Visual showcase
7. **Cultures** - 4 countries' perspectives
8. **Canada** - Local context
9. **Recipe** - Mango Sticky Rice with safety
10. **Video** - Placeholder for tutorial
11. **Safety** - Food handling best practices
12. **Word Search** - Interactive 14×14 puzzle
13. **References** - APA citations
14. **Footer** - Credits and disclaimer

---

## 🎮 Word Search Details

- **Puzzle Size**: 14×14 grid
- **Words**: 15 mango-related terms
- **Directions**: Horizontal, vertical, diagonal (both forward and backward)
- **How to Play**: Click first letter → click last letter → word highlights
- **Reset Button**: Generates completely new random puzzle

### Word List
1. MANGO
2. TROPICAL
3. ALPHONSO
4. COCONUT
5. THAILAND
6. INDIA
7. MEXICO
8. STICKY
9. CULTURE
10. LASSI
11. CHUTNEY
12. ORCHARD
13. HARVEST
14. VITAMIN
15. SWEET

---

## 📊 Grid Layouts Used

```css
/* Auto-fit cards (responsive) */
grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));

/* 2-column (responsive at 640px) */
grid-template-columns: 1fr 1fr;
@media (max-width: 640px) {
  grid-template-columns: 1fr;
}

/* 3-column image grid */
grid-template-columns: repeat(3, 1fr);

/* Recipe: unequal columns */
grid-template-columns: 1fr 1.4fr;
```

---

## 🔤 Font Sizes Quick Reference

| Size | Use Case | Exact Value |
|------|----------|-------------|
| Extra Large | Hero h1 | clamp(3rem, 8vw, 5.5rem) |
| Large | Section h2 | clamp(1.8rem, 4vw, 2.6rem) |
| Medium | Subheading h3 | 1.3rem |
| Normal | Body text | 16px |
| Small | Secondary text | 0.9rem |
| Tiny | Labels/tags | 0.75rem |

---

## 📱 Responsive Breakpoints

```css
/* Mobile: Changes below 640px width */
@media (max-width: 640px) {
  .what-grid { grid-template-columns: 1fr; }
  .img-grid { grid-template-columns: 1fr 1fr; }
  .canada-grid { grid-template-columns: 1fr; }
}
```

---

## ⌨️ CSS Animation Durations

| Animation | Duration | Timing |
|-----------|----------|--------|
| Scroll reveal clip-path | 0.05s | linear |
| Shape entrance | 1.2s opacity + 2s transform | ease |
| Fade slide up | 1s | ease |
| Hover effects | 0.2s | default |
| Cell transitions | 0.15s | default |

---

## 🎨 Visual Hierarchy

### Text Color Hierarchy
1. **Dark Text** (`--text: #1a1a1a`) - Main body
2. **Muted Text** (`--text-muted: #6b6b6b`) - Secondary
3. **Mango Dark** (`--mango-dark: #C07D0E`) - Accent/emphasis
4. **White/Light** - On dark backgrounds

### Border Hierarchy
1. **Card Border** - 1px solid --border
2. **Section Border** - 1px solid --border
3. **Info Box Border** - 1px solid #F5A62340 (transparent)

---

## 🔗 External Resources Used

- **Google Fonts**: DM Serif Display + DM Sans
- **No JavaScript Libraries**: Pure vanilla JS
- **No CSS Frameworks**: Custom CSS only
- **No Build Tools**: Single HTML file only

---

## ✅ Browser Support

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Android Chrome)
- ✅ Print-friendly

---

## 🛠️ Troubleshooting

### Word Search not working?
- Check JavaScript isn't disabled
- Verify browser supports ES6 (not IE11)

### Fonts look wrong?
- Check internet connection (Google Fonts need network)
- Fallback fonts will load if internet unavailable

### Page looks broken on mobile?
- Viewport meta tag handles responsive design
- Check you're not zoomed in (pinch to zoom)

### Colors not changing when I modify CSS?
- Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)
- Use browser DevTools to check actual CSS values

---

## 💾 How to Save/Share

### Send to Others
1. Zip the entire `mango333` folder
2. Share the `.zip` file
3. Recipient extracts and opens `index.html`

### Keep as Backup
- Copy `mango333` folder to external drive
- Keep original in cloud storage (Google Drive, OneDrive)

### Print Version
- Open in browser
- Ctrl+P (or Cmd+P) to print
- Page designed to look good in print

---

## 📞 Quick Customization Checklist

- [ ] Change primary color (--mango variable)
- [ ] Update project title
- [ ] Replace emoji with real photos
- [ ] Add YouTube video
- [ ] Update references to your sources
- [ ] Change student name/date in footer
- [ ] Add school name
- [ ] Modify course code (HFC3M)
- [ ] Test on mobile
- [ ] Check all links work
- [ ] Proofread all text

