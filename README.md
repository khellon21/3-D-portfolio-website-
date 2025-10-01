# Khellon Patel - 3D Portfolio Website

An interactive 3D portfolio website built with React Three Fiber, featuring a digital desk/workbench aesthetic with floating interactive objects.

## Features

- 🎨 Interactive 3D scene with React Three Fiber
- 🖱️ Clickable 3D objects for navigation
- 💫 Smooth animations and hover effects
- 📱 Responsive design
- 🌙 Dark theme with neon accents

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

If the browser didn’t open automatically, copy the URL shown in the terminal.

### How to Use

- The 3D scene loads with a desk setup. Use your mouse to orbit and scroll to zoom.
- Click objects to open sections:
  - Monitor → Projects (each card opens the live site in a new tab)
  - Books → About Me
  - Cubes → Skills
  - Phone → Contact

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview a Production Build

```bash
npm run preview
```

This serves the contents of `dist` at a local URL for final checks.

## Project Structure

```
src/
├── components/
│   ├── Scene3D.jsx          # Main 3D scene
│   ├── ContentOverlay.jsx   # Content sections
│   └── ui/
│       └── button.jsx       # UI components
├── App.jsx                  # Main App component
├── App.css                  # Custom styles
├── main.jsx                 # Entry point
└── index.css                # Global styles
```

## Technologies Used

- React 18
- React Three Fiber
- @react-three/drei
- Three.js
- Tailwind CSS
- Vite
- Lucide React (icons)

## Deployment

You can deploy the Vite `dist` folder to any static host (Netlify, Vercel, GitHub Pages):

- Netlify: drag-and-drop the `dist` folder or connect the repo with Build Command `npm run build` and Publish Directory `dist`.
- Vercel: import the repo; Framework Preset “Vite” is auto-detected.
- GitHub Pages: run a static file host or push `dist` to a `gh-pages` branch.

## Redirects and Project Links

- Project cards in Projects open the real live demos from your previous portfolio:
  - FinanceAI → https://money-management-kp.netlify.app
  - Rxple AI Chatbot → https://rxple-chartbot.netlify.app
  - WEhub → https://wehub-kp.netlify.app
  - Moon Phase Explorer → https://moon-phase-kp.netlify.app
  - AI Code Assistant → https://ai-code-analytics.netlify.app
  - newsAI → https://news-ai-kp.netlify.app
  - Girlfriend Aria → https://girlfriend-aria.netlify.app
  - SplitGuys → https://splitguys.netlify.app

## Interactive Objects

- **Monitor** - Projects section
- **Books** - About section
- **Cubes** - Skills section
- **Phone** - Contact section

Click on any object to view the corresponding section!

## Troubleshooting

- White screen or app doesn’t start: ensure you run `npm run dev` from the project root.
- Blank 3D canvas: check the browser console for errors; make sure dependencies installed successfully (`npm install`).
- Very dark scene: lighting can be tuned in `src/components/Scene3D.jsx`.
- Slow or laggy: close other heavy tabs, and make sure hardware acceleration is enabled in your browser.

## License

MIT


