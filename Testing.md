It is expected that you've got the project up and running. If not, please see [installation guide](https://github.com/Ohtu-project-Eficode/Amandus/wiki/First-time-setup)

# Frontend

Amandus' frontend contains few unit tests which utilize Jest

### How to run

1. Go to `frontend/` folder
2. Run `yarn test`

# Backend

Backend testing consists of multitude of integration and unit tests

### How to run

1. Launch the services with:
   1. `sudo docker-compose -f docker-compose.test.yml up`
2. With new terminal go to `backend/` folder
3. Run `yarn test` to run tests
   1. This can be repeated as many times you wish

### Common errors

#### Docker fails to start

Delete test postgres volumes if something doesn't seem to work:

1. `sudo docker-compose -f docker-compose.test.yml down --volumes`
2. Re-run `up` command with the `--force-recreate` flag
 
   `sudo docker-compose -f docker-compose.test.yml up --force-recreate`

#### No write permission

Depending on your setup the tests might fail because of the write permission issues. Easiest way is to 

`sudo yarn test`

# Token service

### How to run

1. Go to `tokenservice/` folder
2. Run `yarn test`

# End to end tests

Cypress is used for end to end testing. Goal of the e2e tests is to test the system as whole through the same interface a user would use the software.

### How to run

1. Start the application in e2e-testing mode using `sudo docker-compose -f docker-compose.e2etest.yml up`. Do not end this process.
2. Go to `frontend` folder with a new terminal
3. Run `yarn cypress:open` to launch cypress

### Mocks for e2e tests

To ensure reliable and reproducible tests, some parts of the software are mocked. Starting the backend in test environment mode (NODE_ENV=e2etest) enables mocks so that there's no interaction with external services.

- Mocked node fetch
  - Covers requests from backend to git services eg. Github, GitLab and Bitbucket APIs
  - These can be modified and added in [fetch.ts](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/backend/src/tests/mocks/fetch.ts)

- Cypress intercept
  - Mocking entire simple-git did not seem feasible so the functionalities from frontend that make use of simple-git are stubbed using Cypress intercept.
  - These can be found in [commands.js](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/frontend/cypress/support/commands.js)
  - Git operations like pull, push, clone and such are not currently mocked and might require some modifications to software logic to achieve reasonable test cases.

- Test repository for e2e
  - Single test repository is created at the beginning of the server launch which is then used for e2e tests.
  - [TestRepo](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/backend/src/utils/testUtil.ts)
  - As stated, repository only exists locally so remote operations need to be mocked.

# Future considerations

Currently there are no code analyzer or test coverage tools used.
