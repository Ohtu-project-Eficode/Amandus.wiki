# First time setup

Download or clone this repository. You will need `docker`, `docker-compose` and `yarn` on your system. Commands are meant to be executed on root directory if not stated otherwise.

1. Install dependencies on backend, frontend and token service
    1. `cd backend/ && yarn`
    2. `cd frontend/ && yarn`
    3. `cd tokenservice/ && yarn`
2. Create the `.env` files
    1. See [Backend .env](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Environment-variables#backend)
    2. See [Token service .env](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Environment-variables#token-service)
3. Run `sudo docker-compose build`
4. Run `sudo docker-compose up`
     - If database migrations seem to fail at start, run `sudo docker-compose up` again or `sudo docker-compose down --volumes` & `sudo docker-compose up --force-recreate`
5. The application should launch to `localhost:3000`

### Known issues

If you are having issues to get the application launch, we have listed some [known issues](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Known-issues)