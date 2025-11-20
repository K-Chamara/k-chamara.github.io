# Personal Portfolio Website

A modern, responsive personal portfolio website built with vanilla HTML, CSS, and JavaScript.

## Features

- ✨ Modern, clean, and minimalistic design
- 📱 Fully responsive (mobile, tablet, desktop)
- 🎨 Dark theme with purple/blue gradient accents
- 🚀 Smooth scroll animations
- 📋 All required sections (Hero, About, Projects, Skills, Contact)
- 🎯 Easy to customize

## Sections

1. **Hero Section** - Introduction with name, title, tagline, and CV download button
2. **About Me** - Personal description with photo placeholder and core skills
3. **Projects** - Showcase of 3-4 sample projects with tech stacks
4. **Skills** - Technical skills displayed in a modern grid layout
5. **Contact** - Contact form and social media links

## Customization Guide

### 1. Update Personal Information

**In `index.html`:**
- Change the name in the hero section (line ~30)
- Update the title and tagline (lines ~31-32)
- Modify the About Me description (lines ~50-55)
- Update social media links in the Contact section (lines ~150-160)

### 2. Add Your Photo

Replace the SVG placeholder in the About section:
- Option 1: Add an `<img>` tag with your photo
- Option 2: Update the SVG with your initials

### 3. Update Projects

Edit the project cards in the Projects section:
- Update project titles, descriptions, and tech stacks
- Replace GitHub links with your actual project URLs

### 4. Customize Colors

In `style.css`, modify the CSS variables in the `:root` selector:
```css
:root {
    --primary-color: #6366f1;    /* Main brand color */
    --secondary-color: #8b5cf6;  /* Secondary color */
    --bg-dark: #0f172a;          /* Background color */
    /* ... other colors */
}
```

### 5. Add Your CV

1. Add your CV file (PDF) to the project folder
2. Update the CV download button in `script.js` (around line 100):
```javascript
btn.addEventListener('click', (e) => {
    e.preventDefault();
    window.open('path/to/your/cv.pdf', '_blank');
});
```

### 6. Update Contact Form

The contact form currently shows an alert. To make it functional:
- Connect it to a backend service (e.g., Formspree, EmailJS)
- Or integrate with your own server endpoint

### 7. Customize Fonts

The site uses Inter font from Google Fonts. To change:
1. Update the Google Fonts link in `index.html` (line ~8)
2. Update the `font-family` in `style.css` (line ~30)

## Deployment to GitHub Pages

1. Push all files to your GitHub repository
2. Go to repository Settings → Pages
3. Select the `main` branch as source
4. Your site will be live at `https://yourusername.github.io/repository-name`

## File Structure

```
portfolio/
├── index.html      # Main HTML file
├── style.css       # All styles and responsive design
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

Feel free to use this template for your personal portfolio!

---

**Note:** Remember to update all placeholder content, links, and add your actual CV file before deploying.

