# How does it work?

The application is an [ExpressJS](http://expressjs.com) application that [React](http://facebook.github.io/react/) on the client to implement all user interactions.

Since the application is designe to be deployed either on [your own server](Server Instructions) or [webtask.io](Webtask Instructions) the application is bundled using [webpack](http://webpack.github.io/) so single file is required to run the application.

Additionally the application uses two components of the Auth0 developer tools:
 
  - [Lock for Web](https://auth0.com/docs/libraries/lock). As mentioned before this is a UI component that can be used in websites to simplify the creation of a Sign-In/Sign-Up workflow. By using Lock there is no need to implement the usual pages required for login. In this case Lock is used to implement the login workflow for the users that want to change their e-mail address.
  - [Node SDK](https://github.com/auth0/node-auth0). This library provides access to the [Management API](https://auth0.com/docs/api/v2) that allows developers to create applications that can manage the users registered in the Auth0 Tenant. The application uses it to validate that the e-mail address requested is not being already used and to modify the users profile.
  
## Login
The following diagram depicts how the application uses Lock to login the user

![Login Flow](https://cloud.githubusercontent.com/assets/1936786/14944427/2144c528-0fc9-11e6-93fa-7405443ea4e6.png)

## E-mail Update

The following diagram shows how the application uses works once the user has logged in

![Update Flow](https://cloud.githubusercontent.com/assets/1936786/14944428/215dd0cc-0fc9-11e6-90e0-c7961f998d15.png)
