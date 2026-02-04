# NeuralForge AI - Agentic AI Company Website

A professional, modern website showcasing agentic AI solutions with premium design and interactive features.

## 🚀 Quick Start

Simply open `index.html` in your browser to view the website locally.

## 📦 Deployment Options

### Option 1: GitHub Pages (Recommended)

1. **Create a new repository on GitHub**
   - Go to https://github.com/new
   - Name it something like `neuralforge-ai-demo`
   - Keep it public
   - Don't initialize with README

2. **Push your code**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: NeuralForge AI website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/neuralforge-ai-demo.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from branch
   - Branch: main → / (root)
   - Save

4. **Access your site**
   - Your site will be live at: `https://YOUR_USERNAME.github.io/neuralforge-ai-demo/`

### Option 2: Netlify (Drag & Drop)

1. Go to https://app.netlify.com/drop
2. Drag and drop the entire `thermal-ring` folder
3. Your site is live instantly!
4. Optional: Claim the site to get a custom subdomain

### Option 3: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts
4. Your site is deployed!

### Option 4: Cloudflare Pages

1. Go to https://pages.cloudflare.com/
2. Connect your GitHub repository (or upload files)
3. Deploy with one click

## 🎨 Features

- **Modern Design**: Gradient backgrounds, glassmorphism, smooth animations
- **Responsive**: Works perfectly on all devices
- **Interactive**: Scroll animations, hover effects, parallax scrolling
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Performance**: Optimized animations and debounced scroll events

## 📁 File Structure

```
thermal-ring/
├── index.html      # Main HTML file
├── styles.css      # All styling and animations
├── script.js       # Interactive functionality
└── README.md       # This file
```

## 🛠️ Customization

### Change Company Name
Edit the following in `index.html`:
- `<title>` tag
- `.logo-text` content
- Footer company name

### Modify Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    --primary-color: #667eea;
    /* ... more color variables */
}
```

### Update Content
- Hero section: Lines 30-80 in `index.html`
- Solutions: Lines 90-140
- Case studies: Lines 200-280

## 📊 Performance

- Lightweight: ~50KB total (HTML + CSS + JS)
- Fast load times
- Optimized animations
- Mobile-friendly

## 🔒 Security

- No external dependencies (except Google Fonts)
- No data collection
- Static HTML/CSS/JS only

## 📝 License

Free to use and modify for your projects.

---

**Built with ❤️ for agentic AI companies**
