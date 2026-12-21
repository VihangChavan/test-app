# quiz-cli

## Project overview

Quiz CLI is an interactive terminal game for people learning JavaScript. Pick a programming category, answer multiple-choice questions, and review your results before deciding whether to play again. You can answer all questions in a category or choose a shorter round of three or five when enough questions are available.

Node.js runs the JavaScript ES modules and provides the file-reading APIs used to load the JSON question bank. npm runs the start and test scripts in `package.json`.

## Setup instructions

**Prerequisites:** Node.js 18 or newer and npm (for the commands below).

1. Open a terminal in the project root, the directory containing `package.json`.
2. Check that Node.js and npm are available:

   ```sh
   node --version
   npm --version
   ```

3. Obtain a complete checkout before starting. The current checkout is missing four files required by `index.js`: `src/input.js`, `src/quiz.js`, `src/colors.js`, and `data/questions.json`. Ask the repository maintainer where to get them. `npm install` will not restore these project files; the manifest declares no third-party dependencies.

## Usage examples

Once you have the missing files, run this from the project root:

```sh
npm start
```

1. At `Choose a category:`, pick any listed category.
2. At `How many questions?`, choose `All questions`.
3. Press Enter when prompted, then enter the number of your answer for each question. Press Enter between questions when prompted.
4. After the final answer, look for the quiz results and the `Would you like to play again?` prompt. Decline to end the session.

The welcome banner and category menu indicate that startup worked; the results and replay prompt indicate that you completed a round. This flow is based on `index.js` and was not run.

## File structure

| File | Role |
| --- | --- |
| `index.js` | CLI entry point. Loads questions, prompts for a category and round length, and runs the quiz loop. |
| `package.json` | Declares the Node.js version requirement, ES module mode, and npm scripts. |
| `Readme.md` | Setup and first-use guide. |

The entry point also references files not included in this checkout: `src/input.js` for terminal prompts, `src/quiz.js` for the quiz and results, `src/colors.js` for terminal formatting, and `data/questions.json` for categories and questions.

## Any other relevant details extracted from the codebase

`npm test` runs Node.js's built-in test runner (`node --test`) from the project root. No test files are present in the current checkout, so a successful exit alone would not verify that the quiz works.

