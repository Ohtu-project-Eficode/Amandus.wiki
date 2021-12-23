# Frontend

### Running frontend alone

1. Go to `frontend` folder
2. Run `yarn` to install depencies
3. Run `yarn start` and the application should launch to `localhost:3000`

### Technologies used

- Typescript
- React
- Material-UI
- Apollo Client
- Monaco editor
- Docker
- ESLint


# Backend

### Running backend alone

1. Go to `backend` folder
2. Run `yarn` to install depencies
3. Run `yarn tsc` to compile
4. Run `yarn start` and the server should launch to `localhost:3001`

### GraphQL queries and mutations

- Start the development version locally and open GraphQL Playground in `localhost:3001/graphql`

### Technologies used

- Typescript
- Node.js
- GraphQL
- Express
- Docker
- ESLint


# Token service

### Running token service alone

1. Go to `tokenservice` folder
2. Run `yarn` to install depencies
3. Run `yarn dev` and the token service should launch to `localhost:3002`

### Technologies used

- Typescript
- Node.js
- Express
- Docker
- ESLint


# Database

### Development

- to gain access for existing database:
  - `sudo docker-compose up` in the background to run services
  - `sudo docker-compose run userdata bash`
- to connect with database created: `psql --host=userdata --username=ohtu_user --dbname=account_database`

  - password is ohtupassword
  - These values can be edited with the `userdata/userdata.env` but make sure to change dev scripts in `backend/package.json` as well if you wish to do that

- while in database \d shows tables etc.
- to destroy volume: `docker-compose down --volumes`

### Migrations

- Make sure you have the development `docker-compose` running while attempting these commands

- Tables created with backend scripts
  - `yarn migrate-up-dev` for localhost development & `yarn migrate-up-prod` for other use cases
- Tables removed with:

  - `yarn migrate-down-dev` for localhost development & `yarn migrate-down-prod` for other use cases

- Migrations are needed when:
  - Tables are changed (more or less tables or different fields in tables)
- Development `docker-compose` also runs the `yarn migrate-up-dev` command to create database tables during startup so everything should work automatically

Below is the described database structure

![Database](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/Amandus%20DB.png)

### Technologies used

- PostgreSQL

# Architecture
![amandus architecture](https://github.com/Ohtu-project-Eficode/Amandus/raw/staging/documentation/imgs/architecture.png)

# Additional information

- You can find installation guide [here](https://github.com/Ohtu-project-Eficode/Amandus/wiki/First-time-setup)
- Information about tests can be found [here](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Testing)