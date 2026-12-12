# Contacts Manager

A full-stack contacts app built in 2022: an Angular single-page app with NgRx state management and a PrimeNG UI, backed by a Node.js/Express REST API and MongoDB.

> An earlier project, kept as an archive. For current work, see my pinned repositories.

## Features

- Create, view, edit and delete contacts, with editing in a dialog
- Reactive forms with validation, a loading indicator and toast notifications
- App state managed with NgRx (actions, reducers, effects, selectors)
- REST API in Node.js and Express (full CRUD), with data stored in MongoDB
- End-to-end tests with Cypress, unit tests with Karma

## Tech stack

Angular 13 · TypeScript · RxJS · NgRx · PrimeNG · Node.js · Express · MongoDB · Cypress · Karma

## Running locally

Requires Node.js and a local MongoDB instance (on macOS: `brew services start mongodb-community`).

1. Start the API: in `node-backend/`, run `npm install`, then `nodemon`.
2. Start the frontend: in the project root, run `npm install`, then `ng serve`, and open http://localhost:4200/.
3. Run the tests: `ng test` for unit tests and `npx cypress open` for end-to-end tests.
