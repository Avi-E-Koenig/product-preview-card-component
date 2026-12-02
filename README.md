# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive product card for a perfume: photo, category, name, description, sale and original price, and an Add to Cart button. The image stacks on top on phones and sits beside the content from tablet width up, and each layout loads its own image crop.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Product preview card with the perfume photo beside the product details](./screenshot.jpg)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/product-preview-card-with-picture-art-direction-and-figma-tokens-zBCzKTKHT_)
- Repository URL: [github.com/Avi-E-Koenig/product-preview-card-component](https://github.com/Avi-E-Koenig/product-preview-card-component)
- Live Site URL: [avi-e-koenig.github.io/product-preview-card-component](https://avi-e-koenig.github.io/product-preview-card-component/)

## My process

Values come from the Figma file (colors, five text presets, spacing and radius). I verified the build by measuring the card against the Figma frames at mobile (375px) and desktop (1440px), and checked the layouts in between down to 320px.

### Built with

- Semantic HTML5 markup (`article`, `picture`, `s`, `button`)
- CSS custom properties mirroring the Figma tokens
- CSS Grid
- Mobile-first layout with one `em` breakpoint
- Google Fonts with variable axes (Fraunces `SOFT`/`WONK`, Montserrat)

### What I learned

**Art direction with `<picture>`.** The starter ships two crops: a landscape one for mobile and a tall one for desktop. A `<source>` with a media query swaps them at the same breakpoint as the layout, so phones never download the desktop image. The `width`/`height` attributes on both reserve space before the image loads:

```html
<picture>
  <source
    media="(min-width: 40em)"
    srcset="./images/image-product-desktop.jpg"
    width="600"
    height="900"
  />
  <img
    src="./images/image-product-mobile.jpg"
    alt="…"
    width="700"
    height="684"
  />
</picture>
```

**Two prices need words, not just styling.** Visually, the struck-through price is obviously the old one. A screen reader would just read "$149.99 $169.99", so the prices get visually hidden labels and the old price uses `<s>` (content that is no longer accurate):

```html
<p class="product__price">
  <span class="visually-hidden">Sale price:</span>
  <span class="product__price-current">$149.99</span>
  <span class="visually-hidden">Original price:</span>
  <s class="product__price-original">$169.99</s>
</p>
```

**Uppercase is a style, not content.** "Perfume" is written normally in the HTML and uppercased with `text-transform`, because some screen readers spell out all-caps words letter by letter.

### What tripped me up

**The design's spacing changes between breakpoints.** The desktop card has 32px between the description, price and button, but the mobile frame uses 24px. I first used 32px everywhere and the mobile card came out 16px too tall. A single `--content-gap` token that changes at the breakpoint fixed it.

**The button was 2px short.** Padding plus the text's line height gives 48px, but in Figma the cart icon sits in an 18px box, which makes the button 50px. A `min-height` matches it without resizing the icon.

**Fraunces has more than a weight axis.** The Figma text sets `SOFT 0` and `WONK 1` in addition to the weight. Instead of requesting only `wght@700` and relying on the font's defaults, the Google Fonts URL pins those axis values explicitly.

### Continued development

- Self-host the fonts (subset WOFF2) instead of using Google Fonts, to drop the third-party request.
- Give the button a real action (an accessible live-region message such as "Added to cart").

### Useful resources

- [MDN – `<picture>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) - Art direction with `<source media>`.
- [Google Fonts CSS API v2](https://developers.google.com/fonts/docs/css2) - How to request custom axes such as `SOFT` and `WONK`.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the structure and reviewed the result; Claude drafted the markup and CSS, pulled exact values from the Figma file, and ran the checks.
- Verification was tool-driven: computed-geometry comparison against the Figma frames, screenshots from 320px to 1440px, automated hover and keyboard focus checks, and WCAG contrast calculations.
- The geometry comparison caught both the mobile spacing and the button height, which were hard to see in screenshots.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
