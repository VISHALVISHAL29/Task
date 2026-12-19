# Vishal's Portfolio Card

A responsive, two-sided personal profile card built with HTML, CSS and vanilla JavaScript. The front displays professional details, technical skills and education. The back presents a professional summary.

## Features

- 3D card rotation around the vertical axis
- Horizontal swipe and mouse-drag gestures
- About and Profile buttons for direct navigation
- Keyboard navigation using the left and right arrow keys when the card is focused
- Shared light and dark themes with a saved preference
- Responsive layout and reduced-motion support
- Animated card entrance

## Project structure

```text
.
├── index.html
└── README.md
```

All page styles and scripts are embedded in `index.html`. No dependencies or build tools are required.

## Getting started

1. Open the project folder.
2. Double-click `index.html` to open it in a browser.
3. Use **About** or swipe horizontally to view the summary. Use **Profile** or swipe again to return.

For local HTTP development, if Python is installed, run the following command from the project folder.

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Controls

| Action | Control |
| --- | --- |
| Flip card | About or Profile button |
| Change theme | Dark mode or Light mode on either side |

Vertical scrolling remains available on touch devices. Theme preferences are stored in browser local storage when available.

## Implementation

- **HTML** provides the profile and summary content.
- **CSS** uses Grid, custom properties, media queries, perspective and 3D transforms for layout, themes and animation.
- **JavaScript** manages the visible face, pointer gestures, keyboard controls and theme persistence.
- The inactive face is marked `inert` to prevent interaction with hidden controls.
- The reduced-motion media query disables entrance and flip transitions for users who request less motion.

## Customization

Edit `index.html` to update the name, role, skills, education and summary. Theme colors are defined as CSS custom properties in `:root` and `:root[data-theme="dark"]`. The flip duration is controlled by the transition on `.card`.

## Browser support

Use a modern browser with support for Pointer Events, CSS 3D transforms and the `inert` attribute. Local storage availability depends on browser settings and how the page is opened.
