# CraftEdge - Crimson Fermentation 🍺

A premium dark-themed React website inspired by the reference design — featuring scroll animations, custom cursor, parallax effects, and a luxe brewery aesthetic.

## 🚀 Run Locally (VS Code)

### Prerequisites
- Node.js (v16+) installed — download from https://nodejs.org
- npm (comes with Node)

### Steps

```bash
# 1. Go into the project folder
cd craftedge-site

# 2. Install dependencies
npm install

# 3. Start the dev server
npm start
```

The site will open at **http://localhost:3000** automatically.

---

## 📦 Deploy to Netlify

### Option 1 — Netlify CLI (fastest)
```bash
# Install Netlify CLI globally
npm install -g netlify-cli

# Build the production bundle
npm run build

# Deploy
netlify deploy --prod --dir=build
```

### Option 2 — Netlify Dashboard (drag & drop)
1. Run `npm run build` — creates a `build/` folder
2. Go to https://netlify.com → "Add new site" → "Deploy manually"
3. Drag the `build/` folder into the upload area
4. Done! 🎉

### Option 3 — GitHub + Netlify Auto Deploy
1. Push this folder to a GitHub repo
2. In Netlify: "Add new site" → "Import from Git"
3. Select your repo, set Build command: `npm run build`, Publish dir: `build`
4. Every push to main will auto-deploy ✅

---

## 🎨 Customization

| File | What to change |
|------|---------------|
| `src/index.css` | CSS variables (colors, fonts) |
| `src/components/Hero.jsx` | Hero content, bottle SVG |
| `src/components/Ingredients.jsx` | Ingredients list |
| `src/components/Timeline.jsx` | History events |
| `src/components/Footer.jsx` | Contact info, links |

## 📁 Project Structure

```
craftedge-site/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.jsx + Navbar.css
│   │   ├── Hero.jsx + Hero.css
│   │   ├── Ingredients.jsx + Ingredients.css
│   │   ├── Timeline.jsx + Timeline.css
│   │   └── Footer.jsx + Footer.css
│   ├── App.jsx
│   ├── App.css
│   ├── index.js
│   └── index.css
└── package.json
```
