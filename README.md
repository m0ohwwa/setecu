# SETEC Institute — Multi-Page Website

A clean, responsive multi-page website built for **SETEC Institute** (Phnom Penh, Cambodia) using **HTML5**, **CSS3**, and **Vanilla JavaScript**.
<img width="1911" height="883" alt="image" src="https://github.com/user-attachments/assets/37b85c27-029a-4843-a9ce-c946a4b8367f" />


## Tech Stack

- **HTML5**: Semantic structure (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>`)
- **CSS3**: CSS Variables, Flexbox, CSS Grid, Glassmorphism (`backdrop-filter`), CSS-only slideshow animation, and responsive media queries (`< 768px`)
- **Vanilla JavaScript**: Client-side bilingual translation (**English / Khmer**) using `localStorage`
- **Google Fonts**: `Open Sans`, `Battambang`, and `Moul`
- **Google Maps**: Embedded campus location map

---

## Folder Structure

```text
setecu.com/
├── css/
│   └── style.css          # Shared stylesheet for all pages
├── js/
│   └── translate.js       # Bilingual (EN / KM) translation script
├── images/                # Campus photos, logos, and banners
├── welcome.html           # Landing / Welcome page (Glassmorphism hero)
├── index.html             # Home page (Overview, Programs, Sidebar, News)
├── contact.html           # Contact details & embedded Google Map
├── academic.html          # Master, Bachelor, and Foundation Year programs
├── internship.html        # Student Internship Program (SIP) & student profiles
├── facilities.html        # Auto-playing CSS slideshow & campus facilities grid
├── about.html             # Institute Vision, Mission, and 5 Main Goals
└── README.md
```

---

## How I Built This Project From Scratch

1. **Planned the Architecture**: Mapped out 7 pages (`welcome.html` + 6 main pages) with a shared navigation bar and footer so every page links seamlessly.

2. **Built Semantic HTML5**: Structured each page with accessible landmarks, proper `<title>`, viewport meta tags, and `data-i18n` attributes for translation.

3. **Designed a Shared Stylesheet (`css/style.css`)**:
   - Used CSS custom properties (`:root` variables) for SETEC's brand colors (Green, MIS Blue, Design Orange, BIT Pink).
   - Created a **clear glass sticky navbar** (`backdrop-filter: blur`) and a **glassmorphism welcome page** (`welcome.html`) with progressive right-side blur.
   - Built a **CSS-only auto-playing slideshow** on `facilities.html` and `about.html` using `@keyframes` and radio inputs.
   - Added responsive breakpoints (`@media (max-width: 768px)`) using Flexbox and CSS Grid.

4. **Added Bilingual Support (`js/translate.js`)**:
   - Implemented a lightweight `translations` dictionary for English (`en`) and Khmer (`km`).
   - Persisted the user's selected language in `localStorage` across all pages and switched Khmer typography to `Khmer OS Battambang` and `Khmer OS Muol`.
5. **Organized Assets**: Separated stylesheets (`css/`), scripts (`js/`), and media (`images/`) for clean maintainability.

---

## How to Run Locally

1. Download or clone the project folder.
2. Open `welcome.html` (or `index.html`) directly in any modern web browser (Chrome, Edge, Firefox).
