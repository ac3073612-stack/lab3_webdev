# Lab 3: Responsive Personal Portfolio Website (Aditya.dev)

## Description
This project upgrades the Lab 2 personal portfolio website (`Aditya.dev`) using modern CSS3 techniques, including **Flexbox**, **CSS Grid**, **relative units (`rem`, `%`, `vh`)**, **CSS keyframe animations**, **smooth hover transitions**, and **responsive media queries**. The portfolio maintains its original dark navy and emerald green design across five structured pages (`Home`, `About`, `Skills`, `Projects`, `Achievements`) along with an interactive `Contact` section.

## Key Enhancements Made for Lab 3
- **Hero Section Enhancement:** Added a continuous color-shifting `@keyframes` animation on the name ("Aditya") and aligned a developer profile avatar on the right side using Flexbox.
- **Flexbox & Grid Layouts:** Replaced static layouts with Flexbox (navigation header, hero alignment, about split section, footer) and CSS Grid (3-column overview/hobbies, 4-column projects and skills).
- **Interactive Hover Effects:** Added smooth `0.3s ease` transitions and elevation hover effects to navigation links, buttons, skill cards, project cards, and timeline milestones.

## Steps to View Responsive Behavior (Breakpoints Tested)
1. Open `index.html` in Google Chrome or any modern browser.
2. Right-click anywhere on the page and click **Inspect** (or press `F12` / `Ctrl + Shift + I`).
3. Click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`) to inspect the responsive breakpoints:
   - **Desktop (`> 992px`):** Horizontal navigation bar, side-by-side Hero text and profile avatar, and 3-column / 4-column card grids.
   - **Tablet (`max-width: 992px`):** 4-column grids adapt to 2 columns, and 3-column grids/About split sections stack cleanly into 1 column.
   - **Mobile (`max-width: 600px`):** The header stacks vertically, the Hero places text above the profile image, and all project/skill cards reflow into a single column.