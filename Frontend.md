# Frontend documentation

### Starting frontend without backend

1. Go to `frontend` folder
2. Run `yarn` to install depencies
3. Run `yarn start` and the application should launch to `localhost:3000`

## Testing
Amandus' frontend contains few unit tests and end to end tests which are made with cypress.

### How to run unit tests
1. Go to `frontend` folder
2. Run `yarn` to install depencies
3. Run `yarn test`

### How to run end to end tests
For all the e2e tests (including those with mocks) to pass, apps' backend needs to be in e2e testing environment (NODE_ENV=e2etest). This enables mocks so that there's no interaction with external services (e.g Github API).

1. Start the application in e2e-testing mode using `sudo docker-compose -f docker-compose.e2etest.yml up`. Do not end this process.
2. Go to `frontend` folder with a new terminal
3. Run `yarn cypress:open` to launch cypress


## Technologies used

* Typescript

* React

* Material-UI

* Apollo Client

* Monaco editor

* Docker

* ESLint
