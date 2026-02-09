# Multi-Page Responsive Website

## Overview

This project is a simple multi-page responsive website built using HTML and CSS.

The goal of this project is to demonstrate:
- Clean and scalable project structure
- Multi-page navigation
- Basic responsive layout
- Clear organization for future expansion

The focus is on structure and maintainability rather than visual design.

---

## Project Structure

The project follows a standard Maven web application structure:


### Explanation

- `index.html` → Homepage  
- `about.html` → Secondary page  
- `assets/` → Static resources
  - `css/` → Stylesheets
  - `js/` → JavaScript files (for future use)
  - `images/` → Images
- `META-INF` and `WEB-INF` → Standard web project configuration folders (not modified for this assignment)

This structure supports easy scaling as more pages and features are added.

---

## How to Run the Project

### Option 1 – Open in Browser
1. Navigate to:
   `src/main/webapp`
2. Open `index.html` in any browser.

### Option 2 – Run on Server (Eclipse)
1. Right-click the project
2. Select `Run As → Run on Server`
3. Choose Apache Tomcat (if configured)

---

## Deployment

This project can be deployed to:

- GitHub Pages (if exported as static files)
- Netlify
- Vercel
- Any static hosting provider
- Any Java web server (Tomcat)

For static deployment, upload only the contents of the `webapp` folder.

---

## Adding New Pages

To add a new page consistently:

1. Create a new `.html` file inside:
   `src/main/webapp`
2. Copy the base structure from `index.html`
3. Update the `<title>` and page content
4. Add a navigation link inside the header menu
5. Reuse the shared CSS file (`assets/css/styles.css`)

This ensures layout and structure remain consistent across pages.

---

## Future Improvements

- Extract header and footer into reusable components
- Add JavaScript interactivity
- Integrate backend (Servlet or Spring Boot)
- Implement routing framework
- Improve UI design system

---

## Author
Michael Vern Genzola

Created as a structured multi-page web project.
