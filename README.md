# Frontend Mentor - Four Card Feature Section Solution

This is my solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK).

The project recreates a responsive feature section with four cards, matching the provided desktop and mobile designs. The layout changes from a three-column desktop arrangement to a single-column mobile layout.

## Table of Contents

- [Overview](#overview)
  - [The Challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [What I Learned](#what-i-learned)
  - [Continued Development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The Challenge

Users should be able to:

- View the four feature cards in the correct desktop layout
- View a stacked mobile layout on smaller screens
- See spacing, shadows, colors, and card borders that match the design
- Read the content clearly at different screen widths

### Screenshot

Add your finished screenshot here:

```md
![Solution screenshot](./screenshot.jpg)
```

### Links

- Solution URL: Add your Frontend Mentor solution link here
- Live Site URL: Add your live project link here

## My Process

### Built With

- Semantic HTML5
- CSS custom properties
- CSS Grid
- Flexbox
- Responsive media queries
- `rem` units for better scaling
- `clamp()` for flexible spacing and typography
- Logical CSS properties like `margin-inline` and `margin-block`
- Google Fonts: Poppins

### What I Learned

This project helped me practice building a responsive layout that changes structure between desktop and mobile.

The desktop version uses CSS Grid to create three main columns:

```css
.features {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, var(--card-width)));
  align-items: center;
  justify-content: center;
  gap: var(--space-xl);
}
```

The middle column contains two cards stacked vertically:

```html
<div class="features__middle">
  <article class="feature-card feature-card--team">...</article>
  <article class="feature-card feature-card--karma">...</article>
</div>
```

On smaller screens, the layout becomes one column:

```css
@media (max-width: 56.25rem) {
  .features {
    grid-template-columns: minmax(0, var(--card-width));
  }
}
```

I also practiced using CSS variables to keep colors, spacing, font sizes, and card sizes organized:

```css
:root {
  --color-red: hsl(0, 78%, 62%);
  --color-cyan: hsl(180, 62%, 55%);
  --color-heading: hsl(234, 12%, 34%);
  --card-width: 21.875rem;
}
```

### Continued Development

In future projects, I want to keep improving:

- Matching design spacing more accurately
- Using CSS Grid for responsive layouts
- Organizing CSS with custom properties
- Writing cleaner semantic HTML
- Testing designs across mobile, tablet, and desktop widths

### AI Collaboration

I used AI assistance to help structure the responsive HTML and CSS, improve the CSS with custom properties, and apply best practices such as relative units, generic font fallbacks, and logical properties.

The final code was still reviewed and adjusted to match the provided challenge design.

## Author

- Frontend Mentor: Zubel Francis

