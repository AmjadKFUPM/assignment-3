# Technical Documentation – Portfolio Project  

## Overview  
This project is a personal portfolio website designed to showcase skills, projects, and contact details. It is built using **HTML, CSS, and JavaScript**, with dynamic features.  

- **index.html** – main structure of the website.
- **styles.css** – theming, responsive design, and animations.
- **script.js** – logic for filtering, API data handling, animations, and user interactions. 

---

## File Structure  
```
assignment-1/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   └── images/
├── docs/
    ├── ai-usage-report.md
    └── technical-documentation.md

```

---

## index.html  
Defines the layout of the site with sections:  

- **Header** – Logo, navigation menu (desktop & mobile), theme toggle.  
- **Hero Section** – Greeting, title, tagline, scroll indicator.  
- **About Section** – Profile, about text, skills grid, and a quote loaded from an API.  
- **Projects Section** – Placeholder for dynamically rendered project cards with a filter for project types.
- **Contact Section** – Contact info and form, that validates inputs and gives proper feedback for a better UX.  
- **Footer** – Branding, quick links, social links, contact info.  

External libraries:  
- Lucide icons (`https://unpkg.com/lucide@latest`).
- Custom `script.js` handles dynamic rendering.

---

## styles.css  
Contains theming, responsive design, and UI styling.  

### Key Features  
- **CSS Variables** for colors, spacing, font sizes, shadows, transitions.  
- **Dark/Light Mode** variables toggled by adding `.light` class on `<body>`.  
- **Header** – fixed with backdrop blur.  
- **Hero** – centered with animated background gradient.  
- **Skills Grid** – responsive card layout.  
- **Projects** – hover effects, overlays, badges.  
- **Contact Section** – cards, form styling.  
- **Footer** – responsive grid and social links.  
- **Animations** – pulse (brightness), bounce (scroll indicator), and fade for reveals.  
- **Responsive Breakpoints**:  
  - Tablet (`max-width: 768px`) → stacked layout.  
  - Mobile (`max-width: 480px`) → smaller profile and simplified layout.  

---

## script.js  

### Configuration (`PERSON` object)  
Stores all portfolio data such as about info, skills, project details, contact info, and social links.

### Main Classes & Functions  
- **ThemeManager:** toggles between light and dark themes, persists user preference.  
- **NavigationManager:** manages responsive navigation and mobile menu toggle.  
- **GreetingManager:** displays time-based greeting in the hero section.  
- **ContactFormManager:** handles validation, loading, and notifications.  
- **renderProjects():** dynamically displays project cards; shows “No projects found” if empty.  
- **loadQuoteFromAPI():** fetches a random quote from a public API with fallback for errors.  
- **initScrollAnimations():** uses IntersectionObserver for fade/slide-in effects.  
- **Tech Filter:** interactive dropdown with checkboxes that filter projects by tech stack.  
- **Section Switch Buttons:** buttons that toggle between information sections smoothly.  
- **Error Handling:** displays clear feedback when API or data loading fails.  
- **updateFooterYear():** automatically updates footer year dynamically.  
- **sortProjects():** Sorts all project entries by their `date` field, ordering them from newest to oldest or vice versa based on the currently selected sort option.

---

## Dynamic Features  
- **Theme Persistence** via `localStorage`.  
- **Dynamic Quote** loading from an API with timeout and fallback.  
- **Projects Filter** using dropdown checkboxes.  
- **Scroll Reveal Animations** for text and images.  
- **Section Switch Buttons** to view different content areas.  
- **Form Feedback** with validation and success/error notifications.  
- **Empty State** message when no projects are displayed.  
---