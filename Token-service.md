# Token service
Amandus utilises an independent token service for managing user's access tokens to different version control services (GitHub / Bitbucket / GitLab). A token is received from the corresponding service when user connects there through Amandus. This access token is then used whenever Amandus needs to perform an action to user's account on that service, such as pushing a new commit from Amandus to the remote repository.  

## Security choices 
The access tokens are not held in a database, but in a data structure within the token service server itself. This allows an extra layer of security, when there is no leakable database file. If the token service gets restarted, all the data disappears, but these tokens are after all expirable and gets refreshed periodically.  

Token service is separated from Amandus backend since the backend is likely to get frequent updates, which leads to frequent resets. If tokens were held in the backend, they would get erased on every reset. Running as an independent service, the tokens are untouched by the backend updates.

## Installation
Requirements: **Yarn**  

Create a `.env` file in the token service root directory and add required variables (see [Environment variables](https://github.com/Ohtu-project-Eficode/Amandus/wiki/Environment-variables) for more specific directions.).  

- Run `yarn` to install dependencies  
- Run `yarn dev` to start server in development mode  
- Server should now be running in `localhost:3002` 

## API
General info:
- path form: `/api/tokens/{user_id}/{service_name}`
- for production build change url from `localhost:3002` to your domain and port.
- Amandus token is created for user when they log in to Amandus. This is separate from the vc service tokens, and used for authentication purposes within Amandus.

**POST** token
```
POST http://localhost:3002/api/tokens/1/github
Authorization: Bearer <amandus_token>
Content-Type: application/json

{
  "serviceToken": {"access_token": <service_access_token>}
}
```
- **service_access_token**: Access token received from a vc service when connected through Amandus.  

**GET** token
```
GET http://localhost:3002/api/tokens/1/github?data=token
Authorization: Bearer <amandus_token>
```
- Note query string `data=token`. This specifies the desired format of the response. In this case it is the actual token.

**GET** status of a token
```
GET http://localhost:3002/api/tokens/1/github?data=state
Authorization: Bearer <amandus_token>
```
- Here the inquired form of response is `state`. This response returns the status of the requested token: is the user connected or not to the service.  

**DELETE** token
```
DELETE http://localhost:3002/api/tokens/1/github
Authorization: Bearer <amandus_token>
```
- Removes tokens of a single service (e.g. github) from the user  

**DELETE** user
```
DELETE http://localhost:3002/api/tokens/1
Authorization: Bearer <amandus_token>
```
- Removes all tokens of the user  

Requests above are usable in [Visual Studio Code REST client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) as is  after filling the amandus token.