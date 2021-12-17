# Setting environment variables

These values are secret and should not be made public. To obtain git services client ids and secrets please see: [Setting up a Github, BitBucket, Gitlab application](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Setting-up-a-Github,-BitBucket,-Gitlab-application)

## For local development

### Backend 

Create `.env` file for backend e.g. `backend/.env` and fill required values 

- `PORT` = defaults to 3001, **not required**
- `JWT_SECRET` = defaults to `changeme`, **not required**
- `GH_CLIENT_ID` = Client ID of GitHub App, **required**
- `GH_CLIENT_SECRET` = Client secret of GitHub App, **required**
- `GH_CB_URL` = GitHub App login callback url, defaults to `http://localhost:3000/auth/github/callback`, **not required for local dev**
- `GL_CLIENT_ID` = Client ID of GitLab App, **required**
- `GL_CLIENT_SECRET` = Client secret of GitLab App, **required**
- `GL_CB_URL` = GitLab App login callback url, defaults to `http://localhost:3000/auth/gitlab/callback`, **not required for local dev**
- `BB_CLIENT_ID` = Client ID of Bitbucket App, **required**
- `BB_CLIENT_SECRET` = Client secret of Bitbucket App, **required**
- `BB_CB_URL` = Bitbucket App login callback url, defaults to `http://localhost:3000/auth/bitbucket/callback`, **not required for local dev**
- `DATABASE_URL` = Postgresql connection URL, **not required for local dev with docker**
- `DATABASE_URL_TEST` = Postgresql connection URL when `NODE_ENV=test`, **required for tests**
- `TOKEN_SERVICE_URL` = `http://tokenservice:3002`

### Token service

Create `.env` file for token service e.g. `tokenservice/.env` and fill required values 

- `PORT` = defaults to 3002, **not required**
- `JWT_SECRET` = defaults to `changeme`, **not required**
- `GL_CLIENT_ID` = Client ID of GitLab App, **required**
- `GL_CLIENT_SECRET` = Client secret of GitLab App, **required**
- `GL_CB_URL` = GitLab App login callback url, defaults to `http://localhost:3000/auth/gitlab/callback`, **not required for local dev**
- `BB_CLIENT_ID` = Client ID of Bitbucket App, **required**
- `BB_CLIENT_SECRET` = Client secret of Bitbucket App, **required**
- `BB_CB_URL` = Bitbucket App login callback url, defaults to `http://localhost:3000/auth/bitbucket/callback`, **not required for local dev**

## For staging / production server

Given you use Docker, fill required values to `docker-compose.server.yml` when setting up your server.