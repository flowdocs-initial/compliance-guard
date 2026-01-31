# 🛡️ ComplianceGuard - B2B Compliance Solutions Website

A professional, modern, responsive website for a B2B compliance company.

## Features

- 🎨 **Modern Professional Design** — Clean, enterprise-focused aesthetics
- 📱 **Fully Responsive** — Mobile-first approach, works on all devices
- ✨ **Smooth Animations** — Hover effects, scroll reveals, counter animations
- 🏗️ **Semantic HTML** — Accessible and SEO-friendly
- 🎯 **Conversion Focused** — Optimized contact forms and CTAs
- ⚡ **Fast Loading** — No frameworks, pure HTML/CSS/JS
- 🌐 **Multi-section** — Hero, Services, Solutions, Standards, About, Testimonials, Contact

## Sections

- **Hero** — Value proposition with trust badges and CTAs
- **Services** — GRC Management, Audit Readiness, Policy Automation, Risk Assessment, Vendor Management, Training
- **Solutions** — Industry-specific compliance (Financial, Healthcare, Technology, E-Commerce)
- **Standards** — Supported compliance frameworks (ISO 27001, SOC 2, HIPAA, PCI DSS, GDPR, etc.)
- **About** — Company overview with statistics
- **Testimonials** — Client success stories
- **Contact** — Professional contact form

## Technologies

- HTML5
- CSS3 (Custom properties, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter, Space Grotesk)
- SVG Icons

## Getting Started

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/flowdocs-initial/compliance-guard.git
cd compliance-guard
```

2. Open `index.html` in your browser or use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server
```

3. Open `http://localhost:8000` in your browser

## Deployment

### Vercel

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts to deploy your site

### Netlify

Drag and drop the `compliance-guard` folder to Netlify Drop, or use Netlify CLI:

```bash
npm install -g netlify-cli
netlify deploy
```

### GitHub Pages

1. Push to GitHub
2. Go to Settings → Pages
3. Select `main` branch and save

## Customization

### Colors

Edit CSS variables in `style.css`:

```css
:root {
    --primary: #0a66c2;
    --secondary: #1e293b;
    --accent: #f59e0b;
}
```

### Fonts

Change fonts in `index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font&display=swap" rel="stylesheet">
```

### Content

Edit text directly in `index.html` sections:
- Hero title and subtitle
- Services and solutions
- Testimonials
- Contact information

## Project Structure

```
compliance-guard/
├── index.html      # Main HTML file
├── style.css       # All styles
├── script.js       # JavaScript functionality
├── README.md       # This file
└── .gitignore      # Git ignore rules
```

## Browser Support

- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Edge (latest 2 versions)

## Performance

- Lightweight (no frameworks)
- Optimized images (SVG)
- Minimal JavaScript
- CSS animations over JS where possible
- Lazy loading ready

## License

MIT License - feel free to use this project for your own needs!

## Credits

Built with professionalism and attention to detail for enterprise B2B clients.

---

**🛡️ Trust ComplianceGuard for your business.**
