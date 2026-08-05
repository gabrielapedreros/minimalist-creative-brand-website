# Ela&Ela: Minimalist Creative Brand Website

## Built With
- React/JSX
- Vite
- CSS (custom styling)
- Git / GitHub

## Video Demo
Link: [https://youtu.be/k6m0R5nDb3Q](https://www.youtube.com/watch?v=ub_DwKQDHv8)

## 🗂️ Folder Structure Overview

### 📁 `public/`
- `images/` → All images used in the website (e.g. background, featured visuals)

### 📁 `src/` (Source Files)
- `App.jsx` → Main app layout and routing
- `main.jsx` → React entry point (renders App to the DOM)
- `index.css` → Global styling
- `assets/` → Logo and other static design assets
- `Components/` → All sections of the site (each has `.jsx` + `.css`)
  - `DiscoverEla/`
  - `Home/`
  - `MeetTheWomen/`
  - `Navbar/`

### 📁 `node_modules/`
- Project dependencies (auto-managed by npm)

### ⚙️ Config & Setup Files
- `.gitignore`
- `index.html`
- `eslint.config.js`
- `vite.config.js`
- `package.json`
- `package-lock.json`
- `README.md`
  
## Project Focus
- Modular component structure
- Responsive design
- Strong visual hierarchy and cohesive flow
- Clean, readable code structure
- Personal branding and voice

# Purpose
I built this website using React with JSX and Vite due to its fast development environment. The modularity in React allowed for each section to be separated into major components that I can easily manage and build upon. This made the development process efficient, where each page had a .jsx and .css file for implementing the style and structure. I used Git to manage version control. 

### Interactive Details

Beyond the core layout, I focused on small touches that make the site feel alive and intentional:

A typing animation on the homepage that draws the eye to key brand words
Hover effects throughout (nav links, category cards) that give subtle visual feedback so the experience feels responsive and polished
An interactive filter system letting visitors explore product categories without leaving the page
Loading states between interactions, so the site never feels like it's just "doing nothing" while content updates

The goal was to create a sleek, intentional, and magnetic website. I designed the website layout with extreme thoughtfulness and a vision, while prioritizing functionality, visual appeal, clear implementation, security, and reliability. This project is just one example of how I approach my work: showcasing the uniqueness each brand has while attracting the right audience. 

This project bridges front-end development with my creative personal interest. The website is of a creative brand concept ahead of its time. Ela & Ela are two women with a versatile resume that do not need cookie-cutter marketing to find success in their skills, just the right website. 

## Status
Completed: Home and Discover Ela&Ela Page (placeholder images for now)
Incomplete: Meet The Women of Ela&Ela
Not published (local-only)

## Why It’s Here
This repo shows how I approach front-end development with a strong sense of **aesthetic design**, **creative branding**, and **component-based structure** using modern tools like React + Vite.

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh
