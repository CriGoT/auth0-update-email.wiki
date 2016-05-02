This document will explain you how to install the application as an auth0 [extension](https://auth0.com/docs/extensions) 

# Enable the extension
Before creating the command make sure you have all the information collected while [preparing the tenant](Prepare your Auth0 tenant)

1. Access the [Extensions](https://manage.auth0.com/#/extensions) section of your Auth0 tenant and click *Create Extension*
   
   <img src='https://cloud.githubusercontent.com/assets/1936786/14946121/d0ae6bac-0ff3-11e6-9099-8aeef470ed2f.png' width='800' />

2. In the *Create Extenseion* window use this url ```https://raw.githubusercontent.com/CriGoT/auth0-update-email/standalone/webtask.json``` and click **Continue**

    <img src='https://cloud.githubusercontent.com/assets/1936786/14946119/d0ada41a-0ff3-11e6-9665-d3728e508885.png' width='400' />

3. Complete the form using the following values, and click **Install**
   - AUTH0_DOMAIN: Use the value Domain copied from the application settings page
   - AUTH0_CLIENT_ID: Use the value Client ID copied from the application > settings page
   - AUTH0_CLIENT_SECRET: Use the value Client Secret copied from the application > settings page
   - AUTH0_CONNECTION: Use the Database connection name copied from the application > connections  page
   - AUTH0_MANAGEMENT_TOKEN: Use the token obtained from the Token Manager

    <img src='https://cloud.githubusercontent.com/assets/1936786/14946120/d0adcd5a-0ff3-11e6-8118-75632eea6c57.png' width='400' />

4. When the installation is complete a list of extensions will be displayed. Click on the item named *Self-Service E-mail Update*

    <img src='https://cloud.githubusercontent.com/assets/1936786/14946260/c0c82a1e-0ff5-11e6-99b5-14b2246525ec.png' />

5. A new browser will open. Copy the address of the installed extension, removing any query string (text after the question mark '?', it included) to register it as a callback

    <img src='https://cloud.githubusercontent.com/assets/1936786/14946272/f8df685e-0ff5-11e6-8974-26d6dd0735b7.png' />

# Register callback in Auth0
To succesfully run the application there is on additional step. You must register the webtask URL as a callback for the application

The steps required to register the callback can be found [here](Register Callback)