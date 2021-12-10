Amandus uses refresh token based authentication, where a refresh token is used after access token gets expired, to get a new pair of tokens. The reason behind all of this is:
* if token was to last forever, user deletion from the database would not invalidate user's token
   * if a database query to check user would be done with every request made, it might slow down the app (if it ever had many users)
* if we used expiring tokens without refreshing them, user would have to log in every time token expires
* etc

Flow goes as follows:

![refresh token flow](https://raw.githubusercontent.com/Ohtu-project-Eficode/Amandus/staging/documentation/imgs/refresh_token_flow.png)

Tokens are JWTs containing user's id and username. Access token is set to expire in 15 minutes and refresh token in 7 days.
## Future considerations
### Refresh token invoking

Currently refresh token gets useless after 7 days after it's creation, but never under any other circumstances. This might be a security risk if the token gets in the wrong hands. Invoking the tokens could happen when:
* a new accessToken/refreshToken pair is generated
* an additional feature "log out from all devices" is used
* password is changed
* admin chooses to do so

Feature can be implemented by using a counter value in a database, which would be incremented every time an invoke is done, after which this number is compared to the one decoded out from the refresh token.
### Separate JWT secrets
Having the same JWT secrets in both access token and refresh token might be a security risk.