# Ayush Rawal — Developer Portfolio

A responsive, single-page portfolio for Ayush Rawal, Full Stack Developer. It presents professional experience, technical skills, selected projects, education, and contact information in a compact digital-resume format.

## Features

- Responsive layout for mobile, tablet, and desktop.
- Light and dark themes. The page follows the system theme until a choice is saved, then stores the selection in localStorage.
- Responsive navigation with a mobile menu and section links.
- Hero profile with a local portrait, role, location, availability, and highlighted skills.
- About, skills, experience, projects, education, and contact sections.
- Project links for PromptBaz, Drift, and SolBot.
- Email and phone links, LinkedIn and portfolio links, and a Copy Email button with success or error feedback.
- Accessible labels, keyboard focus styles, and reduced-motion support.

## Project files

    .
    ├── index.html   # Page markup, CSS, and JavaScript
    ├── profile.jpg  # Profile photograph used in the hero
    └── README.md    # Project documentation

The webpage has no build step, frontend framework, or external runtime dependency. CSS and JavaScript are included in index.html.

## Run locally

Open index.html in a browser. Keep profile.jpg in the same folder so the portrait can load.

Alternatively, start a local static server from this folder:

    python3 -m http.server 8000

Then open [http://localhost:8000](http://localhost:8000).

## Customize

Edit the text and links in index.html to update the profile, project details, and contact information. Replace profile.jpg with another portrait using the same filename if you want to change the hero photo.

Theme colors and responsive breakpoints are defined in the style block. Theme toggling, mobile navigation, active section highlighting, and email copying are handled in the script block.
