# Drashti Diamond Beads — Static Next.js Site

This project is a static Next.js site showcasing a 3D animated "diamond beads" scene using React Three Fiber and Drei. It's optimized for high-resolution displays (4K-friendly layout).

Quick start

1. Install dependencies:

```bash
npm install
```

2. Run development server:

```bash
npm run dev
```

3. Build and export a fully static site:

```bash
npm run export
# output is placed in the `out/` folder
```

Notes
- The 3D scene is in `components/DiamondScene.jsx` (client-side only).
- The app is configured for static export via `next.config.js`.
- For best 4K visuals, open the exported `out/index.html` on a 4K display or deploy the `out` folder to any static host.

Want changes? I can:
- Add product pages and a gallery
- Replace procedural beads with modeled assets or HDR environments
- Add e-commerce integration
# DrashtiDiamond
