Welcome to the 1-Fubar-App wiki!

## Current Deploy Chain
Local dev -> local linting -> local unit & e2e tests -> JSdoc generation -> push to staging -> TravisCI unit testing -> deploy staging -> pull request to master -> Code Review -> TravisCI unit tests -> SauceLabs e2e tests -> deploy live

## Useful Local Commands
Start the server: npm start

Run linter: gulp lint

Run tests (unit then e2e): npm test