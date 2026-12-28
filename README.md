<h1 align="center">Like Button</h1>

<p align="center">Interactive like button with a smooth heart-fill animation, playful pop effect, and randomized particle burst animation in a premium pure-black dark theme.</p>

<div align="center">

 [![HTML5](https://img.shields.io/badge/HTML5-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-blue?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-yellow?logo=javascript&logoColor=222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

</div>

## Features

- Interactive Like and Unlike functionality
- Smooth heart-fill animation
- Playful heart pop effect
- Randomized particle burst animation
- Dynamic particle trajectories
- Premium pure-black dark UI
- Lightweight Vanilla JavaScript
- Responsive design
- Reduced-motion support

## Tech Stack

- HTML5
- CSS3
- JavaScript

## Project Setup

```bash
git clone <repository-url>
cd "Interactive Like button"
code .
```

Open `index.html` with the VS Code Live Server extension, or start a local server with Python:

```bash
python -m http.server 4173
```

Visit `http://localhost:4173`.

## Integration Guide

1. Copy the component markup from `index.html` into the page or container where the button should appear.
2. Add `style.css` to the page with a stylesheet link:

```html
<link rel="stylesheet" href="./style.css">
```

3. Use the actual component markup:

```html
<div class="card" data-proto-card data-cat="effects">
  <div class="card-stage">
    <div class="stage-inner stage-inner--no-btn">
      <button type="button" class="p-pill p23-like" data-proto-like data-liked="false" aria-pressed="false">
        <span class="p23-heart" aria-hidden="true">
          <span class="p23-heart-icon">
            <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path fill-rule="evenodd" clip-rule="evenodd" d="M7.99511 3.42388C6.66221 1.8656 4.4395 1.44643 2.76947 2.87334C1.09944 4.30026 0.86432 6.68598 2.17581 8.3736C3.26622 9.77674 6.56619 12.7361 7.64774 13.6939C7.76874 13.801 7.82925 13.8546 7.89982 13.8757C7.96141 13.8941 8.02881 13.8941 8.0904 13.8757C8.16097 13.8546 8.22147 13.801 8.34248 13.6939C9.42403 12.7361 12.724 9.77674 13.8144 8.3736C15.1259 6.68598 14.9195 4.28525 13.2207 2.87334C11.522 1.46144 9.32801 1.8656 7.99511 3.42388Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </span>
          <span class="p23-particles" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></span>
        </span>
        Like
      </button>
    </div>
  </div>
</div>
```

4. Include `script.js` after the component markup:

```html
<script src="./script.js"></script>
```

5. Scope the component with a dedicated wrapper or container-specific selector to avoid style conflicts. The existing `.card`, `.card-stage`, `.p-pill`, `.p23-like`, `.p23-heart`, and `[data-proto-like]` selectors control the component, while `[data-proto-card]` identifies the component card.

## Customization

Update the actual theme and motion variables declared in `style.css`:

- `--stage-bg` controls the page and card stage background.
- `--stage-fg` controls the foreground text and icon color.
- `--stage-muted` defines the muted dark-theme foreground color.
- `--stage-surface` controls the Like button surface.
- `--stage-accent` controls the pink liked-heart and particle color.
- `--p23-fill-dur` controls the heart fill and stroke transition duration.
- `--p23-pop-dur` controls the heart pop animation duration.
- `--p23-particle-dur` controls the particle burst duration.
- `--p23-particle-dist` controls the particle burst distance.
- `--p23-particle-size` controls the base particle dot size.

```css
:root {
  --stage-bg: #000000;
  --stage-fg: #ffffff;
  --stage-muted: #a1a1aa;
  --stage-surface: #181818;
  --stage-accent: #f40051;
  --p23-fill-dur: 150ms;
  --p23-pop-dur: 350ms;
  --p23-particle-dur: 600ms;
  --p23-particle-dist: 20px;
  --p23-particle-size: 2.5px;
}
```

<div align="center">

<h2 align="center">Author</h2>

<p align="center"><strong>RAHUL DE</strong></p>

<h2 align="center">License</h2>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a></p>

<p align="center"><strong>Created with ❤️ by RAHUL DE</strong></p>

</div>
