# Assignment 2 – Interactive Features (Portfolio)

A personal portfolio website showcasing creative developer skills, originally prototyped with Vite + TypeScript + React using lovable.dev, then transferred to JavaScript, HTML, and CSS for simplicity and portability.

---

## Project Description

This project is a responsive portfolio site with sections for **About**, **Projects**, and **Contact**, along with a a polished gold-accented design. It demonstrates clean UI practices and custom styling without external frameworks.


---

## Dynamic Content
  - **Time-based Greeting**: which is dynamic based on current time.
  - **Projects Filter:** a dropdown with multi-select checkboxes that filters project cards by their `tech` attribute.  
  - **Section Switch Buttons**: toggle between different information sections (e.g., About, Projects, and Contact) with smooth fade-in transitions.

---


## Data Handling
  - **Theme Persistence:** saves and restores the selected Dark/Light theme using `localStorage`.  
  - **Quote API Loader:** fetches a random programming quote from an online API with timeout and fallback message if the API fails.  
  - **Contact Form:** includes validation, loading state, and success/error notifications.  

---

## Animations & Transitions
  - **Scroll Reveal:** elements fade or slide in smoothly when they appear on the screen.  
  - **Hover & State Transitions:** buttons, filters, and dropdowns use soft transitions for better UX.  

---

## Error Handling & User Feedback
  - **API Error Message:** shows a friendly fallback if the quote API fails or times out.  
  - **Loading Indicators:** displays “Loading quote…” while fetching data.  
  - **Empty State:** displays “No projects found” when no projects are available.  
  - **Form Feedback:** prevents multiple submissions and shows success/error responses.  

---

## AI Enhancement
  - **AI-Assisted Development:** used AI tools for drafting code, refining filters, animations, and debugging.  
  - **AI Usage Report:** documented tools, prompts, outputs, edits, and reflections in [ai-usage-report.md](./docs/ai-usage-report.md).  

---


## Setup Instructions

1. Clone or download this repository.
2. Open `index.html` in your preferred browser.  
   *(No build process required since it runs on plain HTML/CSS/JS).*


## 🤖 AI Usage Summary
This project was initially generated with **lovable.dev** (which scaffolded a Vite + React + TypeScript codebase). Later, the code was adapted to **HTML/CSS/JS** with the assistance of **ChatGPT**, preserving the design system and functionality while removing framework dependencies. Furthermore, **ChatGPT** was utilized to create dynamic features such as filters, animations, and API integrations.
For a deeper dive, see [ai-usage-report.md](./docs/ai-usage-report.md).