# Assignment 3 – Advanced Functionality (Portfolio)

A personal portfolio website showcasing creative developer skills, originally prototyped with Vite + TypeScript + React using lovable.dev, then transferred to JavaScript, HTML, and CSS for simplicity and portability.

---

## Project Description

This project is a responsive portfolio site with sections for **About**, **Projects**, and **Contact**, along with a a polished gold-accented design. It demonstrates clean UI practices and custom styling without external frameworks.

---

## 1. API Integration
The website connects to an **external quote API** to display real-time inspirational content inside the About section.

### ✅ Implemented Features:
- **Quote API Fetch:** Uses the free endpoint `https://dummyjson.com/quotes/random` to load and display a random programming-related quote dynamically.
- **Error Handling:** If the API fails or times out, a fallback message (“Couldn’t load quote from API.”) is shown instead of a blank area.
- **Loading Feedback:** Displays “Loading quote…” while waiting for the response.
---

## 2. Complex Logic
The project includes sophisticated JavaScript logic that enhances interactivity and usability.

### ✅ Implemented Features:
- **Project Filtering and Sorting:**  
  - Allows users to **filter projects** by selected technologies (multi-select checkboxes).  
  - Includes **sorting** by project date (Newest → Oldest or vice versa).  
  - Uses dynamic DOM updates for smooth UX without page reloads.
- **Form Validation and Feedback:**  
  - Contact form validates required fields before submission.  
  - Displays a loading animation, success message, and error fallback.  
- **Dynamic Greeting:**  
  - Displays a time-based greeting (“Good Morning”, “Good Afternoon”, or “Good Evening”) depending on the user’s local time. 
---

## 3. State Management
The application keeps track of the user’s theme preference and updates the interface accordingly.

### ✅ Implemented Features:
- **Light/Dark Theme Toggle:**  
  - Users can toggle between light and dark modes.  
  - The chosen theme is **saved in localStorage** and automatically restored on the next visit.
- **Dynamic UI Updates:**  
  - The theme switch instantly updates icons and background colors.
---

## 4. Performance
The website is optimized for fast and smooth performance.

### ✅ Implemented Features:
- **Image Optimization:** Added `loading="lazy"` for images.  
- **Clean Codebase:** Removed unused or repetitive CSS/JS blocks.  
- **Efficient CSS Variables:** Used shared variables for colors, transitions, and spacing.  
- **Script Optimization:** JS loaded with `defer` to avoid render-blocking.
---

## 5. Documentation
- This README explains the implemented features for each grading category.

---

## Setup Instructions

1. Clone or download this repository.
2. Open `index.html` in your preferred browser.  
   *(No build process required since it runs on plain HTML/CSS/JS).*

---

## 🤖 AI Usage Summary
This project was initially scaffolded with **lovable.dev (Vite + React + TS)**, then rewritten to pure **HTML/CSS/JS** using **ChatGPT** for assistance.  
For a deeper dive, see [ai-usage-report.md](./docs/ai-usage-report.md).