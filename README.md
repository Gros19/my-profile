# BK - Full-Cycle Developer Portfolio

A modern, minimal, and professional single-page portfolio website for BK - Full-Cycle Developer. Built with **HTML5, Tailwind CSS, and vanilla JavaScript**.

## 🎨 Design Overview

**Design Style**: Minimal black & white aesthetic inspired by modern developer portfolios
**Color Scheme**: Black (#000000) & White (#FFFFFF) with subtle gradient accents
**Typography**: DM Sans & Inter fonts for clean, professional appearance
**Layout**: Single-page, responsive, grid-based sections

## 📋 Features

### ✅ Implemented Features

- **Responsive Design**: Fully responsive across mobile (375px), tablet (768px), and desktop (1280px+)
- **Smooth Navigation**: Click navigation links to smoothly scroll to sections
- **Dynamic Navigation Bar**: Active section highlighting as you scroll
- **Email Copy Function**: Click email address to copy to clipboard with toast notification
- **Fade-In Animations**: Sections fade in as they come into view (Intersection Observer)
- **Card Hover Effects**: Subtle lift and shadow effects on cards
- **Mobile Menu**: Hamburger menu toggle for mobile navigation
- **Back-to-Top Button**: Fixed button appears after scrolling 300px (optional)
- **Contact Form**: Simple form with checkboxes for project needs
- **Social Links**: Footer with social media icons

### 🎯 Sections

1. **Navigation Bar** - Sticky top navigation with desktop menu and mobile hamburger
2. **Hero Section** - 2-column layout with intro text and gradient decoration
3. **Black Navigation Bar** - Primary navigation with section links and email
4. **About Me** - Brief introduction highlighting full-cycle capabilities
5. **What I'm Offering** - 6-card grid showcasing tech stack and skills
   - Frontend & App (Black card)
   - Backend Design (White card)
   - Strategy & DevOps (White card)
   - Database & Cache (White card)
   - AI & LLM Integration (White card)
   - Infrastructure (White card)
6. **Experience** - Timeline of 5 work experiences with company, role, and details
7. **Case Studies** - Two directly measured case cards (version-mixed RAG / long-term dialog memory) with before-after metrics and a per-case "실측 환경 · 논문과의 변인 차이" box (data, embeddings, hardware, metric, what differs from the paper's original experiment)
8. **Contact** - Contact form and direct email link with copy-to-clipboard
9. **Footer** - Copyright, social links, and build info

## 🚀 Quick Start

### View Locally

```bash
# Navigate to project directory
cd /Users/seoyoung/workspase/my-profile-site

# Option 1: Python (Python 3.x installed)
python3 -m http.server 8000

# Option 2: Node.js (npm installed)
npx serve .

# Option 3: Live Server (VS Code extension)
# Install Live Server extension and right-click index.html → Open with Live Server
```

Then open your browser and navigate to:
- **Python**: `http://localhost:8000`
- **npx serve**: `http://localhost:3000`

## 📦 Tech Stack

- **HTML5**: Semantic markup for accessibility
- **Tailwind CSS v3.4+**: CDN-based utility-first CSS framework
- **JavaScript (Vanilla)**: No frameworks, lightweight and fast
- **Font Awesome 6**: Icon library for visual elements
- **Google Fonts**: DM Sans & Inter typography

### CDN Links

```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Font Awesome Icons -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
```

## 🎨 Design Highlights

### Color Palette
- **Primary**: Black (#000000) - Cards, buttons, navigation
- **Secondary**: White (#FFFFFF) - Background, text contrast
- **Accent**: Subtle gray gradients (#E5E5E5 borders)
- **Text**: Black (#000000), Gray (#666666, #999999)

### Typography
- **Headings**: DM Sans Bold (700), large sizes for hierarchy
- **Body**: DM Sans Regular (400), 16px base
- **Small Text**: Inter Medium (500), 12px for captions

### Spacing & Layout
- Section padding: 80px vertical (py-20), 32px horizontal (px-8)
- Card padding: 32px (p-8)
- Gap between grid items: 24px (gap-6)
- Border radius: 24px (rounded-2xl) to 48px (rounded-3xl)

## 🔧 JavaScript Features

### 1. Smooth Scroll Navigation
```javascript
// Click any #section link to smoothly scroll
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function(e) {
    const target = document.querySelector(this.getAttribute('href'));
    target.scrollIntoView({ behavior: 'smooth' });
  });
});
```

### 2. Active Section Highlighting
- Uses Intersection Observer to detect current section
- Updates navigation links with `.active` class
- Responsive and performant

### 3. Email Copy to Clipboard
```javascript
// Click email button to copy with toast notification
document.getElementById('emailCopy').addEventListener('click', async () => {
  await navigator.clipboard.writeText('aiget0924@gmail.com');
  showToast('Email copied to clipboard! ✓');
});
```

### 4. Fade-In Animations on Scroll
- Elements with `.fade-in-up` animate when entering viewport
- Uses Intersection Observer (no scroll listeners)
- Staggered animation delay for card elements (0.1s increments)

### 5. Mobile Menu Toggle
- Hamburger menu for screens < 768px
- Toggle visibility of mobile navigation menu
- Closes automatically when link is clicked

### 6. Back-to-Top Button
- Appears when scrolling > 300px
- Smooth scroll to top on click
- Debounced scroll listener (300ms)

## 📱 Responsive Breakpoints

```
Mobile: < 768px
- Single column layout
- Hero: Text only
- Cards: 1 column
- Experience: Vertical stack

Tablet: 768px - 1024px
- 2-column layouts
- Experience: Horizontal with side-by-side items
- Larger text sizes

Desktop: > 1024px
- Full 2-3 column grids
- Hero: 2-column grid with decoration
- Experience: Full horizontal layout
- All hover effects enabled
```

## 🎯 CSS Classes & Utilities

### Custom Classes
- `.fade-in-up` - Fade in + slide up animation
- `.slide-in-right` - Slide in from right animation
- `.stagger-children` - Stagger animation for child elements
- `.card-black` - Black card styling with hover effects
- `.card-white` - White card with border and hover
- `.experience-item` - Experience section item styling
- `.section-container` - Max-width container for sections
- `.section-title` - Large centered section heading
- `.section-subtitle` - Smaller subtitle under heading

### Tailwind Classes Used
- Layout: `grid`, `flex`, `gap`, `flex-col`, `items-center`, `justify-between`
- Spacing: `px-8`, `py-20`, `mb-4`, `mt-2`, `gap-6`
- Typography: `text-5xl`, `font-bold`, `text-gray-600`, `uppercase`
- Colors: `bg-black`, `text-white`, `border-gray-200`
- Effects: `rounded-3xl`, `shadow-lg`, `hover:shadow-xl`, `transition-all`
- Responsive: `md:`, `lg:`, `hidden md:flex`

## 🌐 Deployment Options

### 1. GitHub Pages
```bash
git init
git add index.html README.md
git commit -m "Initial portfolio commit"
git remote add origin <your-repo-url>
git push -u origin main

# In GitHub: Settings → Pages → Source: main branch
```

### 2. Netlify
- Drag & drop `index.html` to deploy instantly
- Custom domain support
- Automatic HTTPS

### 3. Vercel
```bash
npm install -g vercel
vercel
```

### 4. Cloudflare Pages
- Connect GitHub repo
- Automatic deployments on push

## ✅ Testing Checklist

### Functionality Tests
- [x] Navigation links scroll smoothly to sections
- [x] Active navigation highlighting works
- [x] Email copy button works with toast notification
- [x] Mobile menu toggle works
- [x] Back-to-Top button appears/disappears correctly
- [x] Form submission works
- [x] All hover effects apply smoothly

### Responsive Tests
- [x] Mobile (375px): Single column, readable text, touch targets ≥ 44px
- [x] Tablet (768px): 2-column layouts, proper spacing
- [x] Desktop (1280px): Full 3-column grids, all effects enabled

### Browser Compatibility
- [x] Chrome/Chromium (latest)
- [x] Firefox (latest)
- [x] Safari (latest)
- [x] Mobile Safari (iOS)
- [x] Chrome Mobile (Android)

### Design Validation
- [x] Black & White color scheme applied
- [x] Card grid layout in Offering section
- [x] Hero 2-column layout responsive
- [x] Black navigation bar at Hero bottom
- [x] Large border-radius on cards (24-48px)
- [x] Subtle shadows and hover effects
- [x] Professional, minimal aesthetic
- [x] Adequate whitespace and padding

### Performance
- [x] Page loads in < 2 seconds
- [x] No console errors or warnings
- [x] CDN resources load properly
- [x] Smooth animations (60 FPS)

### Accessibility
- [x] Keyboard navigation (Tab, Enter)
- [x] Focus visible states
- [x] Color contrast WCAG AA compliant
- [x] Semantic HTML structure
- [x] ARIA labels on icon buttons

## 📝 Customization

### Update Content
Edit these sections in `index.html`:

1. **Hero Section** (line ~250)
   - Change name, title, description
   - Add/remove skill checkboxes

2. **About Section** (line ~380)
   - Update introduction text

3. **Offering Cards** (lines ~390-450)
   - Change card titles and descriptions
   - Update Font Awesome icons

4. **Experience Items** (lines ~455-520)
   - Add/remove experience entries
   - Update company names, roles, dates

5. **Contact Form** (lines ~525-585)
   - Change email address
   - Add/remove form fields or checkboxes

6. **Footer** (lines ~590-610)
   - Update copyright year
   - Add/remove social media links

### Change Colors

Find the CSS section and modify:

```css
/* Primary Black → Change to custom color */
bg-black → bg-[#your-color]

/* White backgrounds → Change to custom color */
bg-white → bg-[#your-color]

/* Text colors */
text-black → text-[#your-color]
text-gray-600 → text-[#your-color]
```

### Update Fonts

Modify the Google Fonts link:

```html
<link href="https://fonts.googleapis.com/css2?family=YOUR+FONT:wght@400;500;700&display=swap">
```

Then update in CSS:

```css
body {
  font-family: 'Your Font', sans-serif;
}
```

## 🚀 Performance Optimization Tips

1. **Minify for Production**
   - Use tools like HTML Minifier, CSS Minifier, JS Minifier
   - Reduces file size by 30-50%

2. **Remove Tailwind Warning**
   - Use offline Tailwind CSS build instead of CDN
   - Install: `npm install -D tailwindcss`

3. **Lazy Load Images** (if added)
   - Use `loading="lazy"` attribute on img tags

4. **Cache Busting**
   - Add version numbers to external resources

## 🐛 Troubleshooting

### Issue: Tailwind styles not loading
**Solution**: Ensure CDN script is in `<head>` and internet connection is active

### Issue: Animations not smooth
**Solution**: Check browser hardware acceleration settings; some older browsers may need CSS animation adjustments

### Issue: Email copy not working
**Solution**: Ensure HTTPS (or localhost) for clipboard API; some older browsers need polyfills

### Issue: Mobile menu stuck open
**Solution**: Clear browser cache or use incognito mode; check for CSS conflicts

## 📄 License

This portfolio website is open source and free to use. Feel free to fork and customize for your own use.

## 👨‍💻 About

**BK - Full-Cycle Developer**

Specializing in:
- Frontend: React, React Native, Flutter
- Backend: Spring Boot, FastAPI, LangChain
- DevOps: Kubernetes, Jenkins, ArgoCD, GitOps
- AI/ML: OpenAI, LangGraph, Langflow, RAG
- Infrastructure: Docker, Hyper-V, WireGuard VPN, IoT

Email: aiget0924@gmail.com

---

**Last Updated**: January 2026
**Built with**: HTML5 + Tailwind CSS + Vanilla JavaScript
