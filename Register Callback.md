This document will explain you how to register the application callback URLs in the Auth0 Application 

# Register callback in Auth0

To succesfully run the application you must register the webtask URL as a callback for the application

1. Login to the [Auth0 Management Portal](https://manage.auth0.com)

2. Navigate to the [Applications](https://manage.auth0.com/#/) section and open the application settings

   <img src='https://cloud.githubusercontent.com/assets/1936786/14945122/15004e56-0fe0-11e6-9ff7-4ebd7fab2c45.png' widht='800' />

3. In the field *Allowed Callback URLs* enter the address you collected during the deployment process.
   
   <img src='https://cloud.githubusercontent.com/assets/1936786/14945121/14d648cc-0fe0-11e6-9081-99d97b1679c0.png' widht='800' />

4. Scroll down and click **Save Changes**

You can now verify the application is working by browsing the url you just added to the Application