# Experiment 4: Responsive Web Design Using Bootstrap and Tailwind CSS

## Aim

To design and implement responsive web pages using modern CSS frameworks — **Bootstrap** and **Tailwind CSS** — and understand their approaches to responsive layout and styling.

## Technologies Used

- HTML5
- Bootstrap 5.3.3
- Tailwind CSS
- Responsive Web Design
- Bootstrap Grid System
- Tailwind Utility Classes

## Experiment Structure

```text
Experiment4/
│
├── PartA/
│   └── index.html
│
└── PartB/
    └── index.html
```

---

## Part A — Responsive Web Page Using Bootstrap

**File:** `PartA/index.html`

Part A demonstrates the creation of a responsive website using **Bootstrap 5.3.3**.

The page contains:

- Responsive Bootstrap navbar
- Collapsible navigation menu
- Hero section
- Responsive image
- Bootstrap buttons
- Service cards
- Responsive Bootstrap grid
- Footer

### Responsive Grid

Bootstrap's grid system is used to automatically adjust the service cards according to screen size.

```html
<div class="col-md-6 col-lg-4">
```

This allows the cards to adapt across different devices.

### Bootstrap Components Used

- `navbar`
- `container`
- `row` and `col`
- `card`
- `btn`
- `img-fluid`
- Spacing utilities
- Typography utilities
- Responsive breakpoint classes

---

## Part B — Responsive Web Page Using Tailwind CSS

**File:** `PartB/index.html`

Part B creates a similar responsive webpage using **Tailwind CSS**.

Unlike Bootstrap's predefined components, Tailwind uses **utility classes directly inside HTML elements** to create custom designs.

The page contains:

- Navigation bar
- Responsive hero section
- Responsive image
- Call-to-action buttons
- Service card grid
- Hover effects
- Footer

### Responsive Grid

Tailwind responsive utility classes are used to change the number of columns according to screen size.

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
```

The layout displays:

- **Mobile:** 1 column
- **Medium screens:** 2 columns
- **Large screens:** 3 columns

### Tailwind Concepts Used

- Utility-first styling
- Flexbox
- CSS Grid
- Responsive breakpoints
- Spacing utilities
- Typography utilities
- Background and text colors
- Rounded corners
- Shadows
- Hover effects
- Responsive width classes

---

## Bootstrap vs Tailwind CSS

| Bootstrap | Tailwind CSS |
|---|---|
| Component-based framework | Utility-first framework |
| Provides predefined components | Provides utility classes |
| Uses classes such as `btn` and `card` | Uses classes such as `bg-blue-600` and `rounded-lg` |
| Rapid development with ready-made UI | Greater control over custom designs |
| Responsive Bootstrap grid | Responsive utility classes |

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/Tanvig/BackendDevelopment.git
```

2. Navigate to:

```text
Backend Lab/Experiment4
```

3. Open either:

```text
PartA/index.html
```

for the **Bootstrap implementation**, or:

```text
PartB/index.html
```

for the **Tailwind CSS implementation**.

4. Resize the browser window to observe the responsive behavior.

> An internet connection is required because Bootstrap and Tailwind CSS are loaded through CDN links.

## Learning Outcomes

After completing this experiment, we are able to:

- Understand the purpose of CSS frameworks.
- Build responsive webpages using Bootstrap.
- Use Bootstrap's grid system and predefined components.
- Build responsive webpages using Tailwind CSS.
- Understand Tailwind's utility-first approach.
- Apply responsive breakpoints for different screen sizes.
- Compare component-based and utility-first CSS frameworks.

## Repository

[BackendDevelopment Repository](https://github.com/Tanvig/BackendDevelopment)

---

**Course:** Backend Development  
**Experiment:** 4  
**Topic:** Responsive Web Design Using Bootstrap and Tailwind CSS
