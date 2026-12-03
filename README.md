<h1 align="center">3-column preview card component</h1>

<p align="center">
  <b>Three car rental cards, built with HTML and CSS from a Frontend Mentor design.</b>
</p>

<p align="center">
  <img src="images/banner.png" alt="3-column preview card component on desktop" width="100%">
</p>

<p align="center">
  <a href="https://omaruevo.github.io/3-column-preview-card-component/"><b>Live demo</b></a> ·
  <a href="https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-">Challenge</a>
</p>

---

## Description

This is my solution to the [3-column preview card component challenge](https://www.frontendmentor.io/challenges/3column-preview-card-component-pH92eAR2-) on Frontend Mentor.

There are three cards for renting a car: sedans, SUVs and luxury. Each one has an icon, a title, a short text and a "Learn More" button. On desktop the cards sit next to each other as one block, and on mobile they stack on top of each other.

## Features

- Built to the mobile (375px) and desktop (1440px) designs
- The "Learn More" buttons turn into a white outline on hover and keyboard focus
- On desktop the buttons line up at the bottom, even if the texts have different lengths
- Works on screens from 320px wide up to large monitors
- All colors and font sizes are CSS variables

## Built with

- HTML for the structure of the cards
- CSS with variables, Grid and Flexbox, written mobile first (fonts: [Big Shoulders Display](https://fonts.google.com/specimen/Big+Shoulders) and [Lexend Deca](https://fonts.google.com/specimen/Lexend+Deca))

No frameworks or libraries are used.

## What I learned

Each card sets its own color in one variable, and both the background and the button text use it. So the three cards share all the same CSS, and only the color changes:

```css
.card {
  --card-color: var(--gold-500);
  background-color: var(--card-color);
}

.card--suvs {
  --card-color: var(--cyan-800);
}

.card__button {
  color: var(--card-color);
}
```

I also learned that `margin-top: auto` on the button pushes it to the bottom of a flex column, which keeps all three buttons on the same line on desktop.

## Project structure

```
3-column-preview-card-component/
├── index.html        # The cards
├── css/
│   └── style.css     # Design and layout
├── images/           # Car icons, favicon and the picture in this README
├── .gitignore
├── LICENSE
└── README.md
```

## Acknowledgments

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).

## License

This project is licensed under the [MIT License](LICENSE).
