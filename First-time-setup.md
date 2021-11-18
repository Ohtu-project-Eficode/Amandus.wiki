## First time setup

1. Setup `docker`, `docker-compose` and `yarn`, if not already installed.
2. Clone the repository
1. Create the `.env` file in `/backend` with the proper values (see `backend/.env.dist`)
     * See [Backend documentation](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend) for more details on environment values
2. Install backend and frontend node modules
    1. `cd backend/ && yarn`
    2. `cd frontend/ && yarn`
3. Run `sudo docker-compose build`
4. Run `sudo docker-compose up`
     * If database migrations seem to fail at start, run `sudo docker-compose up` again or `sudo docker-compose down --volumes` & `sudo docker-compose up --force-recreate`
5. The application should be viewable in `localhost:3000`