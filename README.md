# Liquid Glass UI

✨ A cinematic full-viewport hero template with **liquid glass effects**, **blur-fade animations**, and a modern dark UI.

Built with Tailwind CSS, Lucide icons, and vanilla JavaScript — zero build tools required, just open the HTML file.

## Features

- **Liquid Glass Effect** — `.liquid-glass` CSS class with gradient border glow and backdrop blur
- **Full-Screen Video Hero** — cinematic background with bottom blur overlay (CSS mask)
- **Staggered Entrance Animations** — `blurFadeUp` keyframes with configurable delay per element
- **Glass Card System** — `.glass-card` for dark glassmorphism content panels
- **Popup System** — reusable modal overlay with scale-in animation
- **Loading Screen** — animated spinner that auto-hides when video is ready
- **Anti-Debugging** — disables right-click and F12/Ctrl+Shift+I/Ctrl+U
- **Responsive** — mobile-first, adapts from 375px to 4K
- **No Build Tools** — single HTML file, CDN dependencies only

## Quick Start

1. Clone or download `index.html`
2. Open in any browser — that's it!
3. Replace `src="your-video.mp4"` with your own video URL
4. Customize the hero text, colors, and content

## Usage

```html
<!-- Liquid Glass Button -->
<button class="liquid-glass rounded-full px-6 py-2 text-white">
  Click Me
</button>

<!-- Glass Card -->
<div class="glass-card rounded-2xl p-6">
  <h2 class="text-white">Your Content</h2>
</div>

<!-- Animated Element -->
<h1 class="animate-blur-fade-up" style="animation-delay: 300ms">
  Animate In
</h1>
```

## CSS Classes

| Class | Purpose |
|-------|---------|
| `.liquid-glass` | Button with gradient border glow + backdrop blur |
| `.glass-card` | Dark glassmorphism card panel |
| `.animate-blur-fade-up` | Entrance animation (opacity 0 to 1, blur 20 to 0, translateY 40 to 0) |
| `.blur-overlay` | Full-screen bottom blur with CSS mask gradient |
| `.popup-in` | Popup scale-in animation |
| `.animate-fade-slide-up` | Scroll-triggered fade-in for content sections |
| `.loader-ring` | CSS loading spinner |

## Dependencies

Loaded via CDN — no installation needed:

- **[Tailwind CSS](https://tailwindcss.com)** (v3+) — utility-first CSS framework
- **[Inter](https://fonts.google.com/specimen/Inter)** — Google Font, weights 300-700
- **[Lucide](https://lucide.dev)** — open-source icon library

## Customization

### Video Background
Replace the `<source>` URL in `index.html`:
```html
<video autoplay loop muted playsinline>
  <source src="your-video.mp4" type="video/mp4">
</video>
```

### Colors
The palette is pure black + white with glass effects. Adjust the `rgba()` values in the CSS:
- `.liquid-glass` background: `rgba(255, 255, 255, 0.01)`
- `.glass-card` background: `rgba(255, 255, 255, 0.05)`

### Animation Timing
Adjust `animation-delay` inline styles on any element:
```html
<div class="animate-blur-fade-up" style="animation-delay: 500ms">
```

## Browser Support

- Chrome 90+
- Firefox 90+
- Safari 15+
- Edge 90+
- Mobile Chrome/Safari (iOS 15+)

## License

MIT — free for personal and commercial use.