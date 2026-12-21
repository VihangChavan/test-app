# quiz-cli

## High-Level Description

Quiz CLI is an interactive command-line quiz game for people learning JavaScript. Choose a programming category and how many questions to answer, respond to numbered choices, then review your quiz results. You can start another round or quit.

## Features and tools

**Features**
- **Category-based quizzes:** Choose a category of programming questions.
- **Flexible quiz length:** Answer all available questions or select three or five when the category has enough questions.
- **Scored results and replay:** Review the results after answering and choose whether to play again.

**Tools**
- **Node.js 18 or newer:** Runs the command-line application; the project uses JavaScript ES modules and Node.js built-in APIs.
- **npm:** Runs the scripts declared in `package.json`. No third-party dependencies are declared there.
- **JSON question data:** The entry point loads quiz questions from `data/questions.json`.

## Project Structure

```text
.
├── index.js                  # CLI entry point; loads questions and runs the quiz flow
├── package.json              # Project metadata, Node.js requirement, and npm scripts
├── src/                      # Imported input, quiz, and terminal-color modules
└── data/questions.json       # Quiz categories and question data loaded at startup
```

The files under `src/` and `data/` are referenced by `index.js`, but were not present in the repository's listed file tree when this README was prepared. Their roles above reflect those imports and runtime paths; confirm they are available before running the application.

## Setup instructions

**Prerequisites:** Node.js 18 or newer and npm.

1. Open a terminal in the project root (the directory containing `package.json`).
2. Confirm Node.js and npm are installed:

   ```sh
   node --version
   npm --version
   ```

3. No package installation is currently required: `package.json` declares no third-party dependencies, and no lockfile was listed. There are no configuration or database initialization steps shown in the available project files.
4. Ensure the imported modules in `src/` and the question file `data/questions.json` exist in your checkout. They are required by `index.js`.

## Getting Started

From the project root, start the interactive quiz:

```sh
npm start
```

Choose a category and question count from the prompts, answer the numbered questions, and review your results. The application should display a welcome banner and category prompt, followed by a results summary when the selected questions are complete. This command is documented in `package.json`; it has not been run as part of preparing this README.

To run the available test script:

```sh
npm test
```

