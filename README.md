# Vitrea Studio — iOS App Publishing Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/vitrea-ios-publishing-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive vanilla HTML/CSS/JavaScript reconstruction of the supplied 7.03-second screen recording (720 × 1280, 30 fps).

## Run
1. Extract `vitrea-ios-publishing-dashboard.zip`.
2. Open `index.html` in Chrome, Edge, Firefox or Safari.
3. No npm install, build system or server is required.

Optional local server:
```bash
python3 -m http.server 8000
```
Open `http://localhost:8000`.

## What the recording shows

The dashboard is branded **vitrea** and the video title reads **“iOS app publishing dashboard”**. The interface uses a dark glassmorphism style: layered translucent panels, blurred backdrop, curved glass-like shapes, subtle borders, pale blue highlights and compact studio navigation.

### Navigation visible
- Overview
- Apps
- Releases
- Reviews
- Audience
- Growth
- Payouts
- Team

A slim left rail shows search, create, app/release/review shortcuts, settings and appearance controls.

### Overview screen
- Proceeds: $888,310
- Downloads, last 7 days: 46,406
- Average rating: 4.41
- Ratings panel: 3.99 and star-distribution bars
- Your apps cards: Tally 3.12, Driftwood 2.0, Paperleaf 5.0.2

### Other screens observed
- **Releases:** Release Board columns: In development, TestFlight, In App Review, Ready for sale, Live. Visible sample cards include Tally, Driftwood, Cinder, Paperleaf and Herbarium.
- **Audience:** Active subscribers (20,546 in the overview of that screen), trial-to-paid conversion (43.1%), downloads (192,460) and a Plans donut.
- **Apps:** A large Tally app detail/summary card appears during the app tab walkthrough.
- **Reviews, Growth, Payouts, Team:** These are present in the navigation. Their complete page content is not clearly shown in the recording; the runnable project supplies coherent demo views for them rather than claiming exact source recovery.

## Readable source code shown in the video

The lower editor panel is titled `glass.ts`, with breadcrumb `src › glass.ts › paintMap`. The following readable code is transcribed from the visible screen:

```ts
// the rim: pushed along the normal, like a meniscus
const depth = -d;
if (depth < band) {
  const t = 1 - depth / band;
  const amp = Math.pow(t, 2.2) * Math.min(depth / 1.2, 1)
    * o.strength * scale * 0.5;
  vx += nx * amp;
  vy += ny * amp;
}
px[k] = Math.max(0, Math.min(255, 128 + (vx / scale) * 254));
px[k + 1] = Math.max(0, Math.min(255, 128 + (vy / scale) * 254));

// one backdrop pass per pane, then lens replaces the frost
f.ready.then(() => {
  if (el.__lg === id && el.isConnected)
    el.style.setProperty('backdrop-filter', `url(#${f.id})`);
});
```

The snippet appears to implement a glass/lens distortion map: a meniscus-like rim pushes pixels along a normal vector, clamps pixel-channel values, then applies an SVG filter as a CSS backdrop filter after the resource is ready. The interpretation is based on the visible code excerpt; the full original glass rendering implementation is not shown.

## Implemented interactions
- Switch all eight navigation tabs.
- Overview dashboard with KPI cards, proceeds chart and ratings distribution.
- App cards open a quick detail toast.
- Release board with stage filters and drag-and-drop between columns.
- Reviews screen with app filter, reply composer and flag action.
- Audience dashboard with subscriber chart and plans donut.
- Growth, Payouts and Team demo pages.
- New release / app / team invite modal.
- CSV export for the current demo table.
- Sidebar collapse, dark/light appearance toggle, search prompt and notification feedback.
- Responsive mobile layout and horizontal release-board scrolling.

## Project structure
- `index.html` — dashboard structure
- `styles.css` — dark glass UI, responsive layout, charts and panels
- `app.js` — sample data, page rendering and interactions
- `README.md` — run instructions and source transcription

## Demo limitations
This is a frontend-only reconstruction. Numbers, app names and reviews are local sample data based on what can be read in the short video and supplemented with illustrative demo records where needed. There is no Apple App Store Connect API, authentication, actual app upload/signing, TestFlight integration, payment processor, server database or real review sync. The glass distortion shader from the video is documented, but the original SVG/WebGL filter implementation and original project assets are not present; the dashboard glass appearance is recreated with CSS blur and translucent layers.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
