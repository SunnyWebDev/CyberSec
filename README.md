# 🛡️ CyberSec Portfolio Website

A modern, responsive portfolio website designed specifically for cybersecurity professionals, ethical hackers, and security researchers. Built with HTML5, CSS3, and JavaScript, featuring a sleek dark theme with neon green accents that perfectly captures the cybersecurity aesthetic.

## ✨ Features

### 🎨 Design & UI
- **Dark Theme**: Professional dark color scheme with neon green (#00ff41) accents
- **Responsive Design**: Fully responsive layout that works on all devices
- **Modern Typography**: Uses Orbitron (for headings) and Roboto (for body text) fonts
- **Smooth Animations**: CSS animations and transitions for enhanced user experience
- **Custom Scrollbar**: Styled scrollbar matching the theme

### 🚀 Interactive Elements
- **Terminal Window**: Animated terminal interface in the hero section
- **Skill Bars**: Animated progress bars for technical skills
- **Hover Effects**: Interactive hover animations on cards and buttons
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Smooth Scrolling**: Smooth scroll behavior for navigation links

### 📱 Sections
1. **Hero Section**: Eye-catching introduction with terminal animation
2. **About**: Personal information and statistics
3. **Skills**: Technical skills with animated progress bars
4. **Projects**: Showcase of cybersecurity projects and tools
5. **Certifications**: Professional certifications and achievements
6. **Contact**: Contact form and social media links

### 🔧 Technical Features
- **Form Validation**: Client-side form validation with notifications
- **Intersection Observer**: Scroll-triggered animations
- **Keyboard Shortcuts**: Ctrl/Cmd + K to focus contact form
- **Scroll to Top**: Floating button to return to top
- **Loading States**: Button loading states for better UX

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **JavaScript (ES6+)**: Interactive functionality and animations
- **Font Awesome**: Icons for UI elements
- **Google Fonts**: Typography (Orbitron & Roboto)

## 📁 File Structure

```
cybersecurity-portfolio/
├── index.html              # Main HTML file
├── css/
│   └── styles.css          # Main stylesheet
├── js/
│   └── script.js           # JavaScript functionality
├── assets/                 # Additional assets (if any)
├── images/                 # Image files (if any)
└── README.md              # This file
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. The website will load immediately - no build process required

### Local Development
For local development, you can use any local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (if you have http-server installed)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 🎯 Customization

### Colors
The color scheme is defined using CSS custom properties in `css/styles.css`:

```css
:root {
    --primary-color: #00ff41;      /* Neon green */
    --secondary-color: #ff006e;    /* Pink */
    --accent-color: #8338ec;       /* Purple */
    --bg-dark: #0a0a0a;           /* Dark background */
    --bg-light: #1a1a1a;          /* Light background */
    /* ... more colors */
}
```

### Content
- **Personal Information**: Update the content in `index.html` with your own information
- **Projects**: Replace the sample projects with your actual cybersecurity projects
- **Skills**: Modify the skill bars to reflect your expertise levels
- **Certifications**: Add your own certifications and achievements
- **Contact Information**: Update email, social media links, etc.

### Images
- Add your own images to the `images/` directory
- Update image paths in the HTML file
- Recommended image formats: WebP, PNG, or JPG

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🎨 Animation Features

### CSS Animations
- **Fade In Up**: Elements animate in when scrolled into view
- **Matrix Flow**: Subtle background animation in hero section
- **Glitch Effect**: Occasional glitch effect on cyber text
- **Pulse**: Pulsing effect on primary buttons
- **Hover Transforms**: Scale and translate effects on hover

### JavaScript Animations
- **Terminal Typing**: Typewriter effect for terminal output
- **Skill Bar Animation**: Animated progress bars
- **Counter Animation**: Animated statistics counters
- **Scroll-triggered Animations**: Elements animate when scrolled into view

## 🔧 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

If you have any questions or need help customizing the portfolio, please open an issue on GitHub.

## 🔒 Security Note

This is a static website with no backend functionality. The contact form is for demonstration purposes only. In a production environment, you would need to implement proper form handling and validation on the server side.

## 🎯 SEO Features

- Semantic HTML structure
- Meta tags for social sharing
- Proper heading hierarchy
- Alt text for images (when added)
- Fast loading times
- Mobile-friendly design

## 🚀 Performance Optimizations

- Minified CSS and JavaScript (recommended for production)
- Optimized images (recommended)
- Efficient CSS Grid and Flexbox layouts
- Minimal external dependencies
- Fast loading animations

## 📊 Analytics Integration

To add analytics, you can include Google Analytics or other tracking scripts in the `<head>` section of `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🎨 Color Palette

The website uses a carefully selected color palette:

- **Primary Green**: #00ff41 (Neon green for highlights)
- **Secondary Pink**: #ff006e (For accents and gradients)
- **Accent Purple**: #8338ec (For secondary elements)
- **Dark Background**: #0a0a0a (Main background)
- **Light Background**: #1a1a1a (Card backgrounds)
- **Text Primary**: #ffffff (Main text)
- **Text Secondary**: #b0b0b0 (Secondary text)

---

**Built with ❤️ for the cybersecurity community**

*Remember: Security is not a product, but a process!* # CyberSec
# CyberSec
# CyberSec
