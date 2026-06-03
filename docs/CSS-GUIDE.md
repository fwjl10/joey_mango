# 🎨 CSS Styling Guide

Complete reference for color scheme, typography, and styling system.

---

## 📐 CSS Variable System (Color Palette)

All colors are defined as CSS custom properties in `:root` for easy customization.

### Primary Color System

```css
:root {
  /* Mango Color Palette */
  --mango: #F5A623;              /* Bright orange - Primary accent */
  --mango-light: #FFF4E0;        /* Very light peach - Backgrounds */
  --mango-dark: #C07D0E;         /* Dark orange - Dark text/borders */
  
  /* Secondary Green (for Canada section) */
  --green: #3B6D11;              /* Dark green - Accent text */
  --green-light: #EAF3DE;        /* Light green - Section background */
  
  /* Neutral Colors */
  --text: #1a1a1a;               /* Dark gray - Main text */
  --text-muted: #6b6b6b;         /* Medium gray - Secondary text */
  --border: #e8e3d8;             /* Beige - Dividers and borders */
  --bg: #FDFAF4;                 /* Off-white - Page background */
  --white: #ffffff;              /* Pure white - Cards and overlays */
  --card-bg: #ffffff;            /* White - Card backgrounds */
}
```

### How to Customize Colors

To change the entire color scheme, modify values in `:root`:

```css
/* Example: Change primary orange to blue */
--mango: #0066FF;
--mango-light: #E6F0FF;
--mango-dark: #003DB8;
```

All elements using these variables will automatically update.

---

## 🔤 Typography System

### Font Families

```css
/* Serif - Used for Headings (DM Serif Display) */
font-family: 'DM Serif Display', serif;

/* Sans-serif - Used for Body Text (DM Sans) */
font-family: 'DM Sans', sans-serif;

/* Monospace - Used for Code/Word Search */
font-family: 'DM Sans', monospace;
```

### Font Sizes & Hierarchy

| Element | Size | Weight | Usage |
|---------|------|--------|-------|
| h1 (Hero) | clamp(3rem, 8vw, 5.5rem) | 400 | Main headline |
| h2 (Section) | clamp(1.8rem, 4vw, 2.6rem) | 400 | Section titles |
| h3 | 1.3rem | 400 | Subsection titles |
| h4 | 0.9rem - 1.1rem | 600 | Card titles |
| Body | 16px | 400 | Normal text |
| Small | 0.8rem - 0.9rem | 400 | Secondary info |
| Tiny | 0.72rem - 0.75rem | 600 | Labels and tags |

### Font Weights Available

- **300**: Light text (rarely used)
- **400**: Regular - body text, headings
- **500**: Medium - emphasis, card titles
- **600**: Bold - labels, section tags

### Line Height

- **1.05**: Headlines (tight spacing)
- **1.15**: Subheadings
- **1.7**: Body text (readable)

---

## 🎯 Component Styling

### Buttons & Interactive Elements

**Primary Button (Word Search Reset)**
```css
.ws-reset {
  border: 1px solid var(--border);
  padding: 0.5rem 1.5rem;
  border-radius: 2rem;
  cursor: pointer;
  transition: all 0.2s;
}
.ws-reset:hover {
  border-color: var(--mango);
  color: var(--mango-dark);
}
```

### Cards

**Standard Card Pattern**
```css
.card {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 1.5rem;
}
```

**Info Box (Mango Light Background)**
```css
.info-box {
  background: var(--mango-light);
  border: 1px solid #F5A62340;
  border-radius: 16px;
  padding: 1.5rem;
}
```

### Tags/Badges

**Small Tag**
```css
.tag {
  background: white;
  border: 1px solid #F5A62350;
  color: var(--mango-dark);
  font-size: 0.8rem;
  padding: 0.25rem 0.75rem;
  border-radius: 2rem;
}
```

**Badge (Hero)**
```css
.badge {
  background: rgba(255,255,255,0.07);
  border: 1px solid rgba(255,255,255,0.14);
  padding: 0.4rem 1rem;
  border-radius: 2rem;
  font-size: 0.8rem;
  color: rgba(255,255,255,0.7);
}
```

### Lists

**Unordered List with Icon**
```css
.producers-list li::before {
  content: '🌍';
  font-size: 1rem;
}
```

**Dish List with Diamond Bullet**
```css
.dishes-list li::before {
  content: '✦';
  color: var(--mango);
  font-size: 0.6rem;
}
```

---

## 🎬 Animation System

### Keyframe Animations

**Float Shape (Vertical Bob)**
```css
@keyframes floatShape {
  0%, 100% { transform: translateY(0px) rotate(var(--rot)); }
  50% { transform: translateY(15px) rotate(var(--rot)); }
}
```

**Fade Slide Up (Entrance)**
```css
@keyframes fadeSlideUp {
  from { 
    opacity: 0; 
    transform: translateY(30px); 
  }
  to { 
    opacity: 1; 
    transform: translateY(0); 
  }
}
```

### Animation Application

```css
/* Staggered entrance for hero elements */
.hero-tag {
  animation: fadeSlideUp 1s ease 0.5s both;
}
.hero h1 {
  animation: fadeSlideUp 1s ease 0.7s both;
}
.hero-badges {
  animation: fadeSlideUp 1s ease 0.9s both;
}
```

### Transitions

```css
/* Smooth color/border transitions */
.nav-links a { transition: color 0.2s; }

/* Transform with shadow transition */
.culture-card { 
  transition: transform 0.2s, box-shadow 0.2s; 
}
.culture-card:hover { 
  transform: translateY(-3px); 
  box-shadow: 0 8px 24px rgba(0,0,0,0.07);
}
```

---

## 📱 Responsive Design

### Breakpoints

```css
/* Default: Desktop/Tablet */
.what-grid { grid-template-columns: 1fr 1fr; }

/* Mobile: Single Column */
@media (max-width: 640px) {
  .what-grid { grid-template-columns: 1fr; }
  .img-grid { grid-template-columns: 1fr 1fr; }
}
```

### Flexible Sizing

**Clamp Function (Responsive Font)**
```css
font-size: clamp(1.8rem, 4vw, 2.6rem);
/* Minimum: 1.8rem | Preferred: 4% of viewport width | Maximum: 2.6rem */
```

**Max-Width Container**
```css
.container {
  max-width: 900px;
  margin: 0 auto;
}
```

---

## 🌊 Layout Patterns

### Flexbox

**Navigation Layout**
```css
nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
```

**Centered Content**
```css
.hero {
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}
```

### CSS Grid

**Auto-Fit Cards**
```css
.facts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.25rem;
}
```

**Two-Column Layout**
```css
.recipe-grid {
  display: grid;
  grid-template-columns: 1fr 1.4fr;
  gap: 2.5rem;
}
```

**Timeline with Fixed Left Column**
```css
.timeline {
  position: relative;
}
.timeline-item {
  display: flex;
  gap: 1.5rem;
}
.timeline-dot {
  width: 56px;
  flex-shrink: 0; /* Prevent shrinking */
}
```

---

## 🎨 Special Effects

### Gradient Text

```css
.hero h1 span {
  background: linear-gradient(to right, #f5d87a, white, #f5a623);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

### Backdrop Blur (Glassmorphism)

```css
nav {
  background: rgba(253,250,244,0.95);
  backdrop-filter: blur(8px);
}
```

### Box Shadow

```css
.culture-card:hover {
  box-shadow: 0 8px 24px rgba(0,0,0,0.07);
}
```

### Clip Path (Scroll Reveal)

```javascript
// In JavaScript - animated via scroll
heroImg.style.clipPath = `polygon(${start}% ${start}%, ${end}% ${start}%, ${end}% ${end}%, ${start}% ${end}%)`;
```

---

## 🌈 Color Usage by Section

### Hero Section
- **Background**: #030303 (black)
- **Text**: white
- **Accents**: Orange gradient (#f5d87a → white → #f5a623)
- **Overlay**: Gradient dark overlay for contrast

### Navigation
- **Background**: Light with blur
- **Logo**: --mango-dark
- **Links**: --text-muted → --mango-dark (hover)

### Main Sections
- **Text**: --text (dark gray)
- **Secondary Text**: --text-muted
- **Borders**: --border (beige)
- **Cards**: --card-bg (white)

### Mango Section
- **Background**: --mango-light
- **Accent Text**: --mango-dark
- **Borders**: #F5A62340 (transparent mango)

### Canada Section
- **Background**: --green-light
- **Text**: --green
- **Card Borders**: #C0DD9760 (transparent green)

### Word Search
- **Selected Cell**: #F5A62340 (transparent mango)
- **Found Cell**: --mango (solid orange)
- **Normal**: white

---

## 🔧 CSS Reset & Defaults

```css
/* Universal Reset */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* HTML */
html {
  scroll-behavior: smooth;
}

/* Body */
body {
  font-family: 'DM Sans', sans-serif;
  background: var(--bg);
  color: var(--text);
  font-size: 16px;
  line-height: 1.7;
}

/* Remove defaults from elements */
button {
  font-family: inherit;
  border: none;
  background: none;
  cursor: pointer;
}
```

---

## 🎯 Customization Checklist

To customize the site:

- [ ] Update `:root` CSS variables for new colors
- [ ] Change Google Fonts link for different typography
- [ ] Modify `--mango`, `--mango-light`, `--mango-dark` for primary color
- [ ] Adjust `clamp()` values for different responsive scaling
- [ ] Update `border-radius` values (currently 16px/14px for rounded corners)
- [ ] Modify animation durations in keyframes
- [ ] Change `grid-template-columns` values for different layouts
- [ ] Update media query breakpoint (640px)

