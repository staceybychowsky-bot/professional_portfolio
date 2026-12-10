# Stacey Bychowsky — Professional Portfolio

The personal portfolio of Stacey Bychowsky, an AI-centric front-end software engineering professional with training in JavaScript, React, HTML, CSS, Git/GitHub and AI-assisted development.

**Live site:** https://staceybychowsky-bot.github.io/professional_portfolio/

![Smash & Groove featured project](smash-and-groove-preview.jpg)

## What's inside

The portfolio is a single responsive page with these sections:

- **Home:** introduction and headshot
- **About:** background in software support, research and team leadership
- **Skills:** technical toolkit from software engineering training
- **Experience:** a timeline of training, technical roles and education
- **Projects:** selected work, led by a featured live project
- **Contact:** email, GitHub and LinkedIn links, plus a sample contact form

## Featured project: Smash & Groove

A responsive, six-page restaurant website built in vanilla JavaScript, HTML and CSS, with no frameworks.

- Searchable, filterable menu with a product details window (sizes, quantity, special instructions)
- Shopping cart that persists in `localStorage`, with promo codes and delivery or pickup pricing
- Validated checkout and table reservation flows, clearly labelled as demos
- Built with AI-assisted development and deployed with GitHub Pages

[Live site](https://staceybychowsky-bot.github.io/smash_and_groove/) · [Repository](https://github.com/staceybychowsky-bot/smash_and_groove)

## Built with

- HTML5 and CSS3, with CSS custom properties for the colour theme
- Responsive layouts using CSS Grid and Flexbox
- A CSS-only mobile navigation menu (no JavaScript needed)
- Accessibility basics: semantic sections, labelled navigation and form fields, visible focus styles and reduced-motion support

## Project structure

```
index.html                     page content
style.css                      all styles, theme variables at the top
Stacey-Headshot.jpg            profile photo
smash-and-groove-preview.jpg   screenshot for the featured project card
```

## Run it locally

Open `index.html` in a browser. No build step or dependencies are needed.

## Customize

- **Colours:** edit the variables in the `:root` block at the top of `style.css` to recolour the whole site.
- **Projects:** each project is an `<article class="project-card">` in the Projects section of `index.html`. Copy one to add a new project. Add the `project-featured` class to make a card span the full width.

## Deployment

The site is published with GitHub Pages from the `main` branch. Changes merged into `main` go live within a minute or two.

## Contact

- GitHub: [staceybychowsky-bot](https://github.com/staceybychowsky-bot)
- LinkedIn: [Stacey Bychowsky](https://www.linkedin.com/in/stacey-bychowsky-a94b903)

© 2026 Stacey Bychowsky
