# Talentino

### Discover Your Interests. Explore Your Potential. Build Your Path.

Talentino is an interactive, web-based educational technology prototype designed to help students explore their interests, understand their preferences, discover potential learning directions, and organize their personal development journey.

The project brings together interest exploration, learning suggestions, practical activities, and personal project tracking in a single interface.

<p align="center">
  <a href="https://mohammadaminzadeh.github.io/talentino/">
    <strong>Live Demo</strong>
  </a>
  ·
  <a href="https://github.com/mohammadaminzadeh/talentino">
    <strong>Source Code</strong>
  </a>
</p>

---

## Overview

Choosing what to learn and where to focus can be challenging, especially for students who are still discovering their interests and abilities.

Talentino explores how a simple digital experience can make this process more structured, accessible, and engaging.

Rather than presenting a single predefined path, the application encourages users to explore different areas, reflect on their preferences, and turn their interests into practical learning experiences.

The current application is primarily presented in Persian.

## Core Concept

Talentino is built around three interconnected stages:

### 1. Discover

Explore different areas of interest and identify subjects worth investigating.

### 2. Explore

Review the resulting interest profile and discover suggested learning directions.

### 3. Develop

Turn interests into practical activities, personal projects, and ongoing learning experiences.

## Features

The current prototype includes the following capabilities:

- **Interest Assessment:** Explore personal interests through an interactive assessment.
- **Interest Analysis:** Calculate scores across different interest domains.
- **Interest Profile:** Present an overview of the user's interests.
- **Learning Suggestions:** Explore potential learning directions based on assessment results.
- **Practical Activities:** Discover activities related to different areas of interest.
- **Project Tracking:** Organize personal projects and development activities.
- **Progress Dashboard:** View relevant personal information in a centralized interface.
- **Local Data Persistence:** Preserve application data in the browser.
- **JSON Backup and Restoration:** Support data backup and restoration where implemented.

> **Important:** Talentino is an exploratory educational prototype. Its assessment and recommendations are not scientifically validated psychological tests, professional career assessments, or definitive educational guidance.

## How It Works

The general application workflow consists of the following stages:

1. The user completes the interest assessment.
2. Responses are associated with different interest domains.
3. The application processes the responses and calculates domain scores.
4. The resulting scores are used to create an interest profile.
5. Suggested learning directions are presented for further exploration.
6. The user can explore practical activities and organize personal projects.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive interface |
| Vanilla JavaScript | Application logic and interactions |
| LocalStorage | Browser-side data persistence |
| JSON | Data backup and restoration |

The project uses native web technologies without requiring a separate frontend framework or package installation.

## Project Structure

```text
talentino/
├── index.html
├── README.md
├── fonts/
│   ├── Vazirmatn-Regular.woff2
│   ├── Vazirmatn-Medium.woff2
│   ├── Vazirmatn-SemiBold.woff2
│   ├── Vazirmatn-Bold.woff2
│   └── Vazirmatn-ExtraBold.woff2
└── images/
    ├── logo-talentino-1.png
    └── logo-talentino-2.png
```

## Getting Started

Talentino is a static web application and can be run locally without a dedicated backend or build process.

### Prerequisites

- A modern web browser
- Git (optional, for cloning the repository)

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/mohammadaminzadeh/talentino.git
   ```

2. Navigate to the project directory:

   ```bash
   cd talentino
   ```

3. Open `index.html` in your browser.

You can also use Visual Studio Code with the Live Server extension for local development.

## Data Storage and Privacy

The current implementation uses browser-side storage for locally persisted application data.

Please keep the following points in mind:

- Data is stored locally in the browser.
- Data is associated with the browser and device being used.
- Data is not automatically synchronized between different devices.
- Clearing browser site data may result in the loss of locally stored information.
- JSON backup and restoration provide an additional way to manage application data where supported.

The current repository does not include a dedicated cloud database or account-based synchronization system.

## Current Scope and Limitations

Talentino is currently an exploratory prototype.

Its present scope should be understood in the context of the following limitations:

- The assessment logic is implemented for exploration and self-discovery, not clinical or psychometric evaluation.
- Recommendations depend on the categories, questions, scoring logic, and information implemented in the application.
- The project does not currently provide professional career counseling.
- The repository does not include a separate backend service.
- Cloud synchronization and multi-device account management are not part of the current implementation.

## Development and AI Assistance

AI tools played a substantial supporting role in the development of this project, including parts of the implementation, coding, and problem-solving process.

I am continuing to study the source code, understand the application's internal logic, review its implementation, and improve my ability to maintain and extend it independently.

This project represents both an exploration of an educational technology idea and an opportunity to develop practical software engineering skills through hands-on learning.

## Future Development

Potential areas for future improvement include:

- Expanding and refining interest categories.
- Improving assessment and scoring logic.
- Enhancing the relevance of learning suggestions.
- Improving accessibility and responsive behavior.
- Refining the user experience and interface.
- Introducing more advanced personalization.
- Exploring backend integration and cloud synchronization.

These are potential development directions, not claims about existing functionality.

## Author

**Mohammad Aminzadeh**

- GitHub: [@mohammadaminzadeh](https://github.com/mohammadaminzadeh)
- Website: [mohammadaminzadeh.github.io](https://mohammadaminzadeh.github.io/)

---

<p align="center">
  <strong>Talentino</strong><br>
  Discover. Explore. Develop.
</p>
