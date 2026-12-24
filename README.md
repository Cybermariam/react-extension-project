# Browser Extensions Manager UI

A responsive and interactive browser extensions management dashboard built with React. The application provides a simple interface for viewing, managing, and organising browser extensions, with features for controlling extension status, filtering extensions, removing items, and switching between light and dark themes.

This project is my solution to the [Browser Extensions Manager UI challenge](https://www.frontendmentor.io/challenges/browser-extension-manager-ui-yNZnOfsMAp) by Frontend Mentor.

## Table of Contents

- [Overview](#overview)
  - [Project Features](#project-features)
  - [Screenshots](#screenshots)
  - [Live Demo](#live-demo)
- [Technologies](#technologies)
- [Getting Started](#getting-started)
- [How It Works](#how-it-works)
- [What I Learned](#what-i-learned)
- [Challenges and Solutions](#challenges-and-solutions)
- [Future Improvements](#future-improvements)
- [AI Collaboration](#ai-collaboration)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

## Overview

The Browser Extensions Manager is a frontend application designed to demonstrate how users can manage a collection of browser extensions through an interactive dashboard.

The interface focuses on usability, responsive design, and interactive functionality while providing a choice between light and dark themes.

### Project Features

- Extension Management:View a collection of browser extensions in an organised card layout.
- Status Control:Toggle individual extensions between active and inactive states.
- Filtering:\*\* Filter the extension list to display all, active, or inactive extensions.
- Remove Extensions:Remove extensions from the displayed collection.
- Theme Switching: Switch between light and dark colour schemes.
- Responsive Layout:Adapt the interface to different screen sizes, including mobile, tablet, and desktop.
- Interactive Elements: Provide interactive controls and visual feedback for user actions.

### Screenshots

Add screenshots of your completed application below.

**Desktop View**

[Browser Extensions Manager Desktop Screenshot](./screenshot.png)

### Live Demo

- **Live Application:** https://reactextensionproject.netlify.app
- **Source Code:** https://github.com/Cybermariam/react-extension-project
- **Frontend Mentor Challenge:** https://www.frontendmentor.io/challenges/browser-extension-manager-ui-yNZnOfsMAp

## Technologies

The project was developed using the following technologies:

| Technology | Purpose |

| React 19 | Building reusable UI components and managing application state. |
| Vite 7 | Development server and frontend build tooling. |
| JavaScript (ES6+) | Application logic and interactive functionality. |
| Tailwind CSS 4 | Styling and responsive layouts. |
| React Icons | Providing icons for interface elements. |
| HTML5 | Structuring application content. |
| CSS | Supporting visual presentation and layout. |

### Development Tools

- Git and GitHub for version control and source code management.
- Netlify for application deployment.
- ESLint for code quality and linting.

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

Ensure you have the following installed:

- Node.js
- npm
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Cybermariam/react-extension-project.git
```

**2. Navigate into the project directory**

```bash
cd react-extension-project
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

**5. Open the application**

Visit the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

### Available Scripts

| Command           | Description                            |
| ----------------- | -------------------------------------- |
| `npm run dev`     | Starts the Vite development server.    |
| `npm run build`   | Builds the application for production. |
| `npm run preview` | Previews the production build locally. |
| `npm run lint`    | Runs ESLint to check the codebase.     |

## How It Works

The application provides several interactive controls for managing the extension list.

1. Extension Status

Users can toggle an individual extension between active and inactive states.

2. Filtering

The filter controls allow users to organise the displayed extensions according to their status:

- All: Displays the complete extension list.
- Active: Displays active extensions.
- Inactive: Displays inactive extensions.

3. Removing Extensions

Users can remove extensions from the displayed collection using the remove control on each extension card.

4. Theme Switching

Users can switch between light and dark themes to change the application's appearance.

5. Responsive Interface

The layout adjusts to different viewport sizes to provide a consistent experience across devices.

## What I Learned

This project provided an opportunity to strengthen my practical understanding of React and frontend development.

Some of the key concepts I practised include:

- Breaking an interface into reusable React components.
- Managing component state using React Hooks.
- Handling user interactions and updating the UI dynamically.
- Rendering lists of data using JavaScript array methods.
- Implementing filtering logic based on selected criteria.
- Passing data and state between parent and child components.
- Applying conditional styling for different interface states.
- Using Tailwind CSS for responsive layouts.
- Organising application code for readability and maintainability.

One particularly valuable learning experience was understanding how state changes in React affect what users see on the screen, especially when multiple components depend on the same data.

## Challenges and Solutions

One of the main challenges was managing the state of individual extensions while ensuring that the interface responded correctly to user interactions.

Implementing the filtering functionality also required understanding how to compare extension statuses with the currently selected filter.

I approached these challenges by breaking the functionality into smaller tasks, testing individual interactions, debugging errors, and referring to documentation and learning resources.

This process helped me develop a better understanding of React state management, component communication, and dynamic rendering.

## Future Improvements

There are several areas I would like to explore and improve as I continue developing my frontend skills:

- Improve state management and data flow between components.
- Refine component structure and reusability.
- Strengthen accessibility, including keyboard navigation and focus management.
- Improve error handling and user feedback.
- Explore more advanced React patterns and application architecture.
- Add automated tests to improve reliability.

## AI Collaboration

I used ChatGPT as a learning and debugging assistant during the development process.

I used AI assistance to:

- Understand unfamiliar React concepts.
- Troubleshoot errors encountered during implementation.
- Explore different approaches to solving development problems.
- Clarify component behaviour and state management.
- Reinforce my understanding of the technologies used.

I used these interactions as learning opportunities to understand the reasoning behind implementation decisions rather than relying solely on generated code.

## Acknowledgements

- [Frontend Mentor](https://www.frontendmentor.io/) for providing the challenge, design resources, and opportunity to practise building realistic frontend applications.
- The React and Tailwind CSS documentation for technical guidance.
- The developer community and learning resources that helped me understand and resolve implementation challenges.

## Author

**Mariam Ademola**

- GitHub: [@Cybermariam](https://github.com/Cybermariam)
- Portfolio: [Osuolale Portfolio](https://osuolale-website.vercel.app)
- Frontend Mentor: [My Frontend Mentor Profile](https://www.frontendmentor.io/)
