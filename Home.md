# How to run locally for development

[First-time setup](https://github.com/Ohtu-project-Eficode/Amandus/wiki/First-time-setup)

1. Setup `docker`, `docker-compose` and `yarn`, if not already installed.
2. Clone the repository
1. Create the `.env` file in `/backend` with the proper values (see `backend/.env.dist`)
     * Check [Backend documentation](/documentation/backend.md) for more details on environment values
2. Install backend and frontend node modules
    1. `cd backend/ && yarn`
    2. `cd frontend/ && yarn`
3. Run `sudo docker-compose build`
4. Run `sudo docker-compose up`
     * If database migrations seem to fail at start, run `sudo docker-compose up` again or `sudo docker-compose down --volumes` & `sudo docker-compose up`
5. The application should be viewable in `localhost:3000`

After this, the application can be started just by running `sudo docker-compose up` in the root directory.

### Connecting to a version control platform
1. [Setting up a Github, Bitbucket, Gitlab application](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Setting-up-a-Github,-BitBucket,-Gitlab-application)
2.


# Other relevant information
[Frontend](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Frontend) - information on running and testing the frontend, and technologies used.

[Backend](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend) - information on running and testing the backend, and technologies used.

[Database](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend) - information on accessing the local database and migrations.


# Troubleshooting
[Known issues and fixes](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Known-issues)