# How does it work?

The application is an [ExpressJS](http://expressjs.com) application that [React](http://facebook.github.io/react/) on the client to implement all user interactions.

Since the application is designe to be deployed either on [your own server](Server Deployment) or [webtask.io](Webtask Deployment) the application is bundled using [webpack](http://webpack.github.io/) so single file is required to run the application.

Additionally the application uses two components of the Auth0 developer tools:
 
  - [Lock for Web](https://auth0.com/docs/libraries/lock). As mentioned before this is a UI component that can be used in websites to simplify the creation of a Sign-In/Sign-Up workflow. By using Lock there is no need to implement the usual pages required for login. In this case Lock is used to implement the login workflow for the users that want to change their e-mail address.
  - [Node SDK](https://github.com/auth0/node-auth0). This library provides access to the [Management API](https://auth0.com/docs/api/v2) that allows developers to create applications that can manage the users registered in the Auth0 Tenant. The application uses it to validate that the e-mail address requested is not being already used and to modify the users profile.
  
## Login
The following diagram depicts how the application uses Lock to login the user

![Login Flow](https://cloud.githubusercontent.com/assets/1936786/14969403/9410d6bc-1098-11e6-9f02-7ab4be19b09e.png)

 - The application uses Lock in [Redirect Mode]((https://auth0.com/docs/libraries/lock/types-of-applications#redirect-mode) to avoid problems with mobile browsers or pop-up blockers.
 - Every time a user access the page, he or she will be prompted to login. Since the e-mail address is used to reset passwords, send PasswordLess authentication codes and confirmations of many other operations,updating it must require to present its latest credentials. 
 - Only the Sign-In option,and only for the specified database connection, will be displayed in the application.
 - The users's information, e-mail and name, is included in the resulting *id_token* because the application request them in the [scope](https://auth0.com/docs/scopes) [Lock authentication parameter](https://auth0.com/docs/libraries/lock/sending-authentication-parameters#scope-string-). This avoids a subsequent call to the token endpoint.
    > If you intend to use more than a couple of attributes of the profile it is better to use Lock to get the profile in a different call. You can find a sample [here](https://github.com/auth0/auth0.js#redirect-mode)
 
## E-mail Update

The following diagram shows how the application uses works once the user has logged in

![Update Flow](https://cloud.githubusercontent.com/assets/1936786/14944428/215dd0cc-0fc9-11e6-90e0-c7961f998d15.png)

The application exposes two endpoints that are used by the page. Both endpoints are secured using Auth0's [express-jwt](https://github.com/auth0/express-jwt) middleware to validate that the user has a valid *id_token*. 
 
 - ```api\isavailable``` This endpoint allows ```GET``` calls and expects a single parameter ```m``` which specifies the e-mail address to validate. This endpoint uses the [List or search users](https://auth0.com/docs/api/v2#!/Users/get_users) operation to validate that the e-mail address is not being used by other user. The search does not provide an exact match condition so the application checks the final results to validate that there is an exact match in the resultset and only returns a value indicating whether the e-mail is available or not.
 
 - ```api\me``` This endpoint allows ```PATCH``` calls and expects a body with the following payload
    
    ```javascript
    {
        "email": "new@email.com"
    }
    ```
    
    The information of the user is obtained from the token and then the endpoint uses the [Update a user](https://auth0.com/docs/api/v2#!/Users/patch_users_by_id) operation to change the user's e-mail address.
    If the operation is successful then the endpoint uses the [E-Mail verification job](https://auth0.com/docs/api/v2#!/Jobs/post_verification_email) operation to request that Auht0 sends a Verification mail.
    
     > If you would like to send the mail yourself or modify the final page displayed after verification you can use the [Create email verification ticket](https://auth0.com/docs/api/v2#!/Tickets/post_email_verification) operation 
 