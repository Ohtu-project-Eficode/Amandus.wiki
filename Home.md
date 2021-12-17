![Alt Text](https://media.giphy.com/media/vFKqnCdLPNOKc/giphy.gif)

# Manual
[For now, this link only](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Manual)

# How to run locally for development

### Getting started

1. [Setting up a Github, Bitbucket, Gitlab application](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Setting-up-a-Github,-BitBucket,-Gitlab-application). Connecting to a version platform for online repository goodness. Git service credential will be needed at next step.
2. [First-time setup (local)](https://github.com/Ohtu-project-Eficode/Amandus/wiki/First-time-setup). After this step, the application can be started just by running `sudo docker-compose up` in the root directory.
3. It would be wise to [run tests](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Testing) to make sure that everything is working correctly.

### Starting the application after initial setup
Run `sudo docker-compose up`.

# Other relevant information
Especially for developers.

[Backend](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend,-frontend,-token-service-&-database-information#backend) - information about backend and technologies used.

[Token service](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend,-frontend,-token-service-&-database-information#token-service) - information about token service and technologies used.

[Frontend](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend,-frontend,-token-service-&-database-information#frontend) - information about frontend and technologies used.

[Database](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Backend,-frontend,-token-service-&-database-information#database) - information on accessing the local database and migrations.

[Future features and Troubleshooting](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Future-features-and-Troubleshooting)

[Summary with future considerations](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Summary): 
* language server 
* robot syntax highlighting 
* authentication & authorization 
* authorizing with external git services
* Simple Git 
* concept design 
* deployment 
* testing

### Definition of done
- Feature is implemented
- Features are tested and tests are passed 
- Documentation is updated to match the state of the application
- Code is reviewed: at least 1 person have accepted changes in the pull request
- The feature works in production environment