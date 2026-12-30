# Backend-quiz

Here is the README for BUILD::QUIZ — Auth & Express Fundamentals, based on the HTML, CSS and JavaScript you provided.

# BUILD::QUIZ — Auth & Express Fundamentals

An interactive, browser-based quiz designed to test understanding of authentication and backend development using Node.js and Express.js.

The quiz covers user registration, login, password hashing, JWT authentication, Express middleware, routing, Mongoose, and environment configuration.

## Overview

BUILD::QUIZ contains **30 questions** divided into two phases:

| Phase | Questions | Description |
|---|---:|---|
| Theory | 10 | Authentication and Express fundamentals |
| Complete the Code | 20 | Complete missing code in practical backend examples |
| **Total** | **30** | **80% required to pass** |

The application provides immediate feedback, explains correct answers, tracks the score, and displays questions answered incorrectly at the end.

## Features

- **Interactive quiz:** Select answers and receive immediate feedback.
- **Two learning phases:** Theory questions followed by practical code-completion questions.
- **Code snippets:** Displays Node.js and Express.js examples with highlighted missing sections.
- **Explanations:** Provides an explanation after every answer.
- **Live score tracking:** Updates the score as questions are completed.
- **Progress bar:** Shows progress through the quiz.
- **Results dashboard:** Displays the final score and separate theory and code scores.
- **Pass/fail assessment:** Requires a minimum score of 80%.
- **Failed assertions:** Lists incorrect answers and their correct responses.
- **Restart functionality:** Allows users to run the quiz again.

## Technologies Used

- HTML5 — application structure.
- CSS3 — responsive styling, layout, animations and visual design.
- JavaScript — quiz logic, question rendering, answer validation and score calculation.
- Google Fonts:
  - JetBrains Mono
  - Space Grotesk

No backend server or database is required to run the quiz.

## Getting Started

### Requirements

You need:
- A modern web browser.
- A text editor such as Visual Studio Code.
- An internet connection for loading Google Fonts.

### Installation

1. Download or clone the project.
2. Save the HTML file as `index.html`.
3. Open the project folder.
4. Double-click `index.html` or open it in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

## How to Use

1. Open the application.
2. Read the introduction and quiz breakdown.
3. Click **RUN BUILD** to begin.
4. Answer each multiple-choice question.
5. Read the explanation displayed after selecting an answer.
6. Click **CONTINUE** to proceed.
7. Complete all 30 questions.
8. Review your final score and any failed assertions.
9. Click **RE-RUN BUILD** to restart.

## Topics Covered

### Phase 1 — Theory

- bcrypt password hashing and salt rounds.
- HTTP response status codes.
- JWT token expiration.
- Environment variables and secret management.
- Express JSON body parsing.
- Authentication versus authorization.
- Password security.
- Express middleware.
- Credential verification.
- JWT verification middleware.

### Phase 2 — Complete the Code

- Express router configuration.
- JSON parsing middleware.
- Password hashing with bcrypt.
- Password comparison during login.
- JWT signing.
- Bearer token extraction.
- JavaScript try/catch.
- HTTP response handling.
- CommonJS exports.
- dotenv configuration.
- Mongoose schemas.
- Async functions.
- Error-handling middleware.
- Route parameters and query strings.
- Express server startup.
- Protected routes.
- MongoDB connection.

## Scoring System

The quiz contains 30 questions.

| Score | Result |
|---|---|
| 24–30 | BUILD PASSED |
| 0–23 | BUILD FAILED |

A minimum of 24 correct answers is required to pass.

## Design

The application uses a dark developer-terminal-inspired interface.

### Colour Palette

| Colour | Purpose |
|---|---|
| `#0a0e0f` | Main background |
| `#10161a` | Panel background |
| `#d4af37` | Gold highlights and buttons |
| `#00d9ff` | Cyan accents |
| `#ff5d5d` | Incorrect answers |
| `#d7e0e0` | Main text |

The interface includes a subtle grid background, terminal-style progress bar, highlighted code snippets and responsive layouts.

## Project Structure

```text
BUILD-QUIZ/
│
├── index.html
└── README.md
```

The application is self-contained. HTML, CSS, JavaScript and quiz questions are included in the main HTML file.

## Future Improvements

Potential improvements include:

- Randomising question order and answer positions.
- Adding a timer and timed quiz mode.
- Saving previous scores.
- Adding difficulty levels.
- Supporting additional backend development topics.
- Adding a review mode with explanations for every question.
- Improving keyboard navigation and accessibility.
- Connecting the quiz to a backend for user accounts and score tracking.

## Author

**Created by:** Lona Matshingana
**Location:** Republic of South Africa
**Year:** 2026
**Contact:** matshinganalona@gmail.com

---

*BUILD::QUIZ — Test your knowledge. Complete the code. Build better backend systems.*

Important code fixes before publishing:

* Your Google Fonts `<link>` is malformed. Replace it with a valid Google Fonts URL.

* The results calculation contains an unused `theoryCorrect` variable; it can be removed.

* The quiz uses `innerHTML` to render question content, so keep question content trusted and controlled.

* The application currently runs entirely in the browser and does not save scores to a database.
