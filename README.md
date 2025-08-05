# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  <!-- - [Useful resources](#useful-resources) -->
- [Author](#author)
<!-- - [Acknowledgments](#acknowledgments) -->

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![](./Frontend-Mentor-Four-card-feature-section-08-04-2025_07_19_PM.png)

### Links

- Solution URL: [Solution](https://www.frontendmentor.io/solutions/four-card-feature-using-flexbox-bDJENlgsIm)
- Live Site URL: [Four Card Feature](https://clembrulee.github.io/four-card-feature/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
<!-- - CSS Grid -->
- Mobile-first workflow

### What I learned

I used a secondary container to group the middle two cards so that when using flexbox it can be manipulated separately.

```html
<div class="middle-card-group">
  <div class="card">
    <h2>Team Builder</h2>
    <p>Scans our talent network to create the optimal team for your project</p>
    <img src="./images/icon-team-builder.svg" alt="Team Builder Icon" />
  </div>
  <div class="card">
    <h2>Karma</h2>
    <p>Regularly evaluates our talent to ensure quality</p>
    <img src="./images/icon-karma.svg" alt="Karma Icon" />
  </div>
</div>
```

Learned to use the ::before pseudo element to create the colored borders on the card.

```css
.card {
  width: 314px;
  height: 250px;
  border: 1px solid hsl(227, 47%, 96%);
  border-radius: 10px;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
  margin: 32px auto;
  padding: 32px;
  border-top-width: 8px;
}
.card::before {
  content: "";
  display: block;
  height: 100%;
  width: 100%;
  border-radius: 10px;
  position: absolute;
  top: 0;
  left: 0;
  z-index: -1;
}

.card:nth-of-type(1)::before {
  background: linear-gradient(0deg, var(--white) 98%, var(--cyan) 98%);
}
main div .card:nth-of-type(1)::before {
  background: linear-gradient(0deg, var(--white) 98%, var(--red) 98%);
}
.card:nth-of-type(2)::before {
  background: linear-gradient(0deg,var(--white) 98%, var(--orange) 98%);
}
.card:nth-of-type(3)::before {
  background: linear-gradient(0deg, var(--white) 98%, var(--blue) 98%);
}

```



### Continued development

Be more efficient in learning how to align and center elements.

<!-- ### Useful resources

- [Example resource 1](https://www.example.com) - This helped me for XYZ reason. I really liked this pattern and will use it going forward.
- [Example resource 2](https://www.example.com) - This is an amazing article which helped me finally understand XYZ. I'd recommend it to anyone still learning this concept.

**Note: Delete this note and replace the list above with resources that helped you during the challenge. These could come in handy for anyone viewing your solution or for yourself when you look back on this project in the future.** -->

## Author

- Website - [Clement Sung](https://github.com/clembrulee)
- Frontend Mentor - [@clembrulee](https://www.frontendmentor.io/profile/clembrulee)


<!-- ## Acknowledgments

This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.

**Note: Delete this note and edit this section's content as necessary. If you completed this challenge by yourself, feel free to delete this section entirely.** -->
