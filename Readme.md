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

