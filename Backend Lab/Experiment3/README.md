# Experiment 3: Responsive Web Page Using CSS Media Queries

## Aim

To design and implement a **responsive web page** using HTML5 and CSS3 that automatically adapts its layout for desktop, tablet, and mobile screen sizes.

## Technologies Used

- HTML5
- CSS3
- CSS Grid
- Flexbox
- Media Queries

## Description

This experiment demonstrates **responsive web design** using CSS media queries. The webpage changes its layout according to the available screen width without using any external CSS framework.

The page consists of:

- Responsive navigation bar
- Header section
- Card-based content section
- Footer
- Different layouts for desktop, tablet, and mobile devices

## Responsive Layout

### Desktop View

For larger screens, the cards are displayed in a **3-column grid**.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

### Tablet View

For screens with a width of **768px or less**, the layout changes to a **2-column grid**.

```css
@media (max-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

The navigation spacing and header font size are also adjusted for smaller screens.

### Mobile View

For screens with a width of **480px or less**, the cards are displayed in a **single-column layout**.

```css
@media (max-width: 480px) {
    .container {
        grid-template-columns: 1fr;
    }

    nav {
        flex-direction: column;
    }
}
```

The navigation bar also changes from a horizontal layout to a vertical layout for better usability on mobile devices.

## Features

- Responsive navigation bar using Flexbox
- Card layout using CSS Grid
- Three-column desktop layout
- Two-column tablet layout
- Single-column mobile layout
- Responsive navigation for smaller screens
- Hover effect on navigation links
- Card styling using shadows and rounded corners
- No external framework required

## File Structure

```text
Experiment3/
│
└── index.html
```

All HTML and CSS required for the experiment are contained in the `index.html` file.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Tanvig/BackendDevelopment.git
```

2. Navigate to:

```text
Backend Lab/Experiment3
```

3. Open `index.html` in any modern web browser.

4. Resize the browser window to observe how the webpage changes for different screen sizes.

## Learning Outcomes

After completing this experiment, we are able to:

- Understand the concept of responsive web design.
- Use CSS media queries to define responsive breakpoints.
- Create layouts using CSS Grid.
- Use Flexbox for responsive navigation.
- Adapt webpage content for desktop, tablet, and mobile devices.
- Build responsive webpages without using external frameworks.

## Repository

[BackendDevelopment Repository](https://github.com/Tanvig/BackendDevelopment)

---

**Course:** Backend Development  
**Experiment:** 3  
**Topic:** Responsive Web Design Using CSS Media Queries
