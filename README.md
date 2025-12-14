# GTG Perfumes Landing Page

A landing page for GTG Perfumes built to match the exact Figma design specifications.

## Features

- ✅ Exact color matching from Figma design
- ✅ Precise typography (Inter & Oxanium fonts)
- ✅ Responsive layout
- ✅ Interactive subscription selection
- ✅ Fragrance selection with radio buttons
- ✅ Collection accordion
- ✅ Comparison table
- ✅ Newsletter signup
- ✅ Smooth scrolling and animations

## Design Specifications

### Colors
- Primary Gradient: `linear-gradient(180deg, rgba(3, 46, 21, 1) 0%, rgba(1, 102, 48, 1) 100%)`
- Text Dark: `#032E15`
- Text Secondary: `#162456`
- Accent Green: `#00C950`
- Light Green: `#0D542B`

### Typography
- Primary Font: Inter (weights: 300, 400, 500, 600, 700, 800)
- Secondary Font: Oxanium (weight: 300)
- Hero Title: 56px, bold (700)
- Section Titles: 36px, semi-bold (600)

## File Structure

```
/
├── index.html          # Main HTML structure
├── css/
│   └── styles.css      # All styling matching Figma design
├── js/
│   └── script.js       # Interactive functionality
├── assets/
│   └── images/         # Image assets from Figma
└── README.md           # This file
```

## Images

All images are included in the `assets/images/` directory. The design uses 18 images downloaded directly from the Figma design file.

## Setup Instructions

1. **Open in browser**:
   - Simply open `index.html` in your web browser
   - Or use a local server:
     ```bash
     python -m http.server 8000
     # Then visit http://localhost:8000
     ```

2. **No dependencies required**:
   - Pure HTML/CSS/JS
   - All images are included in `assets/images/`
   - Fonts are loaded from Google Fonts

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

### Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-gradient: linear-gradient(...);
    --text-dark: #032E15;
    /* ... */
}
```

### Content
Edit text content directly in `index.html`.

### Images
Replace placeholder images in `index.html` with your actual images.

## Notes

- The design uses exact pixel values and spacing from Figma
- All interactive elements are functional
- Responsive breakpoints are included for mobile devices
- Fonts are loaded from Google Fonts

## License

MIT
