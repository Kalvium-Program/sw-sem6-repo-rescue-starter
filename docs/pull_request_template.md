## What changed?

- Added a `.gitignore` file with appropriate ignore rules.
- Removed `.env` from Git tracking
- Removed unnecessary files (`debug.log`, `notes-old.txt`, `untitled.txt`).
- Updated README with correct project information, setup, run and test instructions.
- Added a Pull Request template.

## Why?

To improve repository security, remove unnecessary files, provide clear setup documentation, and maintain a consistent Pull Request review process.

## How to test?

1. Run `npm install` to install dependencies.
2. Run `npm start` to start the application.
3. Open `http://localhost:3000/notices`.
4. Run `npm test` to verify that the tests pass.
5. Run `git ls-files .env` and verify that `.env` is no longer tracked.

## Linked issue

Closes #1