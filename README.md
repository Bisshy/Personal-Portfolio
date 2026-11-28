# Angular Personal Portfolio

<p align="center">
  <img src="screenshots/home.png" alt="Portfolio Preview" width="100%">
</p>

<p align="center">
  <strong>A personal portfolio website built with Angular to showcase my profile, skills, projects, and contact information.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-Frontend-red?logo=angular" alt="Angular">
  <img src="https://img.shields.io/badge/TypeScript-Language-blue?logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/SCSS-Styling-pink?logo=sass" alt="SCSS">
  <img src="https://img.shields.io/badge/Reactive%20Forms-Implemented-brightgreen" alt="Reactive Forms">
</p>

---

## Overview

This project is a personal portfolio website developed as part of the Advanced Frontend Development program at Bincom Academy.

The application presents my profile, background, technical skills, projects, and a contact form. It was built to apply Angular fundamentals in a practical project, with an emphasis on component-based architecture, reusable services, data binding, routing, and form validation.

## Features

- **Home Page:** Introduces me and my development journey.
- **About Page:** Displays my biography and technical skills.
- **Projects Page:** Dynamically displays projects using an Angular service.
- **Contact Page:** A reactive contact form with validation.
- **Navigation:** Client-side navigation using Angular Router.
- **Dynamic Rendering:** Uses `*ngFor` to display lists dynamically.
- **Conditional Rendering:** Uses `*ngIf` to conditionally display content.
- **Form Validation:** Validates required contact form fields.
- **Dependency Injection:** Uses Angular services to separate data from components.

## Screenshots

### Home

![Home Page](screenshots/home.png)

### About

![About Page](screenshots/about.png)

### skills

![Skills Page](screenshots/skills.png)

### Projects

![Projects Page](screenshots/projects.png)

### Contact

![Contact Page](screenshots/contact.png)

## Tech Stack

| Technology     | Purpose                           |
| -------------- | --------------------------------- |
| Angular        | Frontend framework                |
| TypeScript     | Application logic and type safety |
| SCSS           | Styling and layout                |
| HTML5          | Application structure             |
| Angular Router | Page navigation                   |
| Reactive Forms | Form management and validation    |

## Application Routes

| Route       | Component         | Purpose               |
| ----------- | ----------------- | --------------------- |
| `/`         | HomeComponent     | Personal introduction |
| `/about`    | AboutComponent    | Biography and skills  |
| `/projects` | ProjectsComponent | Projects showcase     |
| `/contact`  | ContactComponent  | Contact form          |

## Learning Outcomes

This project helped me practise and strengthen my understanding of:

- Angular component architecture.
- Creating and injecting services.
- Angular routing and navigation.
- Interpolation, property binding, and event binding.
- Structural directives such as `*ngFor` and `*ngIf`.
- Reactive Forms and form validation.
- Organising frontend code into maintainable structures.

## Getting Started

### Prerequisites

- Node.js
- npm
- Angular CLI

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Bisshy/Personal-Portfolio.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Documents/personal-website
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Run the development server:

   ```bash
   ng serve
   ```

5. Open your browser and visit:

   ```text
   http://localhost:4200
   ```

## Live Demo

[View Live Portfolio](https://bisshy.github.io/Personal-Portfolio/)

## Author

Developed by Akinronbi Oluwapelumi as part of my journey towards becoming a professional frontend and mobile application developer.

---

<p align="center">
  Built with Angular ❤️
</p>
