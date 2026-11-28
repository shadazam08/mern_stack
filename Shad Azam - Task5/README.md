# Task - 5 CSS - Laundry Service Hero Section

## CSS - Laundry Service Hero Section

This project is an HTML and CSS webpage created to design and implement the navigation bar and hero section of a laundry service web application using CSS `display: inline` / `inline-block` properties and viewport units (`vw`, `vh`) without using Flexbox.

## Features & Implementation

- **HTML Setup**: Structured a semantic HTML5 document with a proper title and linked external stylesheet (`style.css`).
- **Navbar Design**: Built a navigation bar featuring a brand logo on the left, navigation links (`Home`, `Services`, `About Us`, `Contact Us`) in the center, and the user's name badge on the right using `display: inline` and `inline-block` properties.
- **Hero Section Layout**: Created a two-column hero layout with two side-by-side `<div>` containers:
  - **Left Div**: Contains the main heading (`Revitalize Your Clothes with Expert Laundry Services!`), service description, and a **"Book a service today!"** call-to-action button.
  - **Right Div**: Displays a laundry service illustration scaled cleanly alongside the content.
- **Viewport Fit & Scroll Prevention**: Used `box-sizing: border-box` and viewport units (`vw` and `vh`) so the entire navbar and hero section fit comfortably within a single screen without triggering page scroll.
- **CSS Constraints Followed**: Built purely with `inline` and `inline-block` layout rules—no `display: flex` was used.

## Built With

- **HTML5**: Semantic document structure (`<header>`, `<nav>`, `<main>`, `<div>`, `<img>`).
- **CSS3**: `display: inline` & `inline-block`, Viewport units (`vw`, `vh`), Box Model (`box-sizing`), and typography styling.

## Project Structure

```text
ShadAzam_Task3/
├── index.html
├── style.css
└── README.md