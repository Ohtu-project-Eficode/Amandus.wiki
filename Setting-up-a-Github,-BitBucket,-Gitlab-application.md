# Github

The application has a feature to fetch user details and an authorization tokens from Github, GitLab and BitBucket. This requires settings up corresponding applications and configuring them correctly. The procedures are as follows:

1. Navigate to your personal or organization settings and find the `developer settings` to register a new application.

![Creating an application](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/create_app.PNG)

2. Fill in the details like in the picture below. You may name your OAuth application however you wish. The `callback url` is the most important part here and we set it to `http://65.21.107.16:4000/auth/github/callback` because our application is running at `http://65.21.107.16:4000/`

![Configuring the oauth application](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/oauth_form_server_gh.png)

For local dev, use these values instead:
![Configuring the oauth application for local dev](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/oauth_form_localdev_gh.png)


3. Once you create the application, you are redirected to the configuration page. Here you need to create a client secret and also copy your client id, which will both be used in your `.env` file.

![Setting up details](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/client_details_gh.png)

4. Now you're done. You can also access the settings after creation by navigating to `Installed Github apps`

![Configuration after creating](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/configuration_after_creating.PNG)

5. The application has environment values `GH_CLIENT_ID`, `GH_CLIENT_SECRET` & `GH_CB_URL`. These are the client id, client secret and callback url from your newly created app. The [backend documentation](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend) has more information regarding the environment values.


# Bitbucket
1. Log in to Bitbucket, open your workspace and head over to its settings.  

![Workspace settings direction](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/bb_man_01.png)

2. Click Oauth consumers and **Add consumer**. Add required parameters:
  - **name**: name of your choice for this consumer
  - **callback url**: url to handle the callback from authorisation service back to Amandus.
    - Amandus uses path `http://<domain>/auth/bitbucket/callback` (Change \<domain\> for an address of your own).
    - For local development use `http://localhost:3000/auth/bitbucket/callback/`.
  - **permissions**: Amandus needs a read permission to user's account and email, and read / write permission to repositories.  
 
![Oauth consumer parameters](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/bb_man_02.png)

3. Click save and finally copy the acquired **key** and **secret** to your corresponding `BB_CLIENT_ID` (key) and `BB_CLIENT_SECRET` (secret) variables in your .env files in backend and token service.  

![Bitbucket client id and secret](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/bb_man_03.png)

# Gitlab

1. Head over to GitLab and navigate to the settings. GitLab application can be created by using group or personal account.

2. Application details

- Fill in the application name and redirect uri. In this case `redirect uri` is `https://65.21.107.16:4000/auth/gitlab/callback` because our application is currently running that address. For local development use `http://localhost:3000/auth/gitlab/callback`.
- From the scope list you should check `read_user`, `write_repository` and `read_repository` which will give the necessary authorization for the application to perform actions on user's behalf.

![Registering the gitlab application](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/create_gitlab_app.png)

3. Once you have clicked 'Save application' you are given values which will be used to identify your application with GitLab.

![Gitlab configurations](https://github.com/Ohtu-project-Eficode/Amandus/blob/staging/documentation/imgs/gitlab_configurations.png)

4. These are environment values for `GL_CLIENT_ID`, `GL_CLIENT_SECRET` and `GL_CALLBACK_URL`. Please refer to [backend documentation](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend) how to set them up.