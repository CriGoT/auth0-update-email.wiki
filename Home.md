
#Why?
 
[Auth0](http://auth0.com) s an authentication broker that supports social identity providers as well as enterprise identity providers such as Active Directory, LDAP, Google Apps, Salesforce.

As part of their capabilities Auth0 provides a built-in database identity provider where users can register by themselves without having to use either their corporate or social identities.

To register users must provide their e-mail address and a password and the platform 

![Lock Sign-Up Form](img/signup.png)

[Lock](https://auth0.com/docs/libraries/lock), the UI component provided by Auth0, allows a user reset its password at any given time using the option displayed in the login form.  However, it does not provide a location ot change the user's e-mail address.

![Lock Sign-In Form](img/remember.png)
  
Although most users today have a couple of established e-mail accounts it is a reality that registered users will need to change their e-mail address for different reason. 

#Overview 
 
The Self-Service E-mail Update application is an Express application built to run in a [node.js](http://nodejs.org) server or [Webtask](http://webtask.io) container. It provides the basic functionality required for an Auth0 user to update its own e-mail address without requiring help of the administrators.
 
![Update E-Mail Flow](img/overview.png)

## How does it work?
 
The application uses two components of the Auth0 development tools:
 
  - [Lock for Web](https://auth0.com/docs/libraries/lock). As mentioned before this is a UI component that can be used in websites to simplify the creation of a Sign-In/Sign-Up workflow. By using Lock there is no need to implement the usual pages required for login. In this case Lock is used to implement the login workflow for the users that want to change their e-mail address.
  - [Management API](https://auth0.com/docs/api/v2). This REST API allows developers to create applications that can manage the users registered in the Auth0 Tenant. The application uses it to validate that the e-mail address requested is not being already used and to modify the users profile.
  
 