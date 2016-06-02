![](http://i.imgur.com/Yhtukul.png)

There seemed to be some confusion on the way in which the system handles authentication so I figured I would clear that up.

## How?

When a user makes a request for an authenticated page this will pass through the authentication layer (in a middleware-type fashion) and if the user is not authenticated then it will ask them to log in and if the user is authenticated then the appropriate controller is called etc.

### Login
So when the user logs into the front end, this will make an authentication request to the API server with the username and password. If the authentication is successful the API will return a token and this token will be stored in the users cookies, the front end will then mark the user as authenticated (assuming this is an SPA, this authenticated state can be stored just as easily as another cookie).

### Post Login Authentication

Once the user is logged in and the token is stored in their cookies, all API calls made on the front end will attach the user's token as a header which will authenticate the API calls made for other functionality.

### How secure is this token?

Security is one of my major concerns and the use of a JWT with a salt is the most likely cause of action.

See [here](https://jwt.io/introduction/) for more information.