This document will explain you how to run the application in a [webtask.io](https://webtask.io) server using the code in the repo, if you want to build, or modify, the application visit this [page](Webtask Deployment) 

# Initialize the Webtask Container

[Webtask.io](http://webtask.io) is platform that allows developers to run code in a secure isolated environment.

All Auth0 tenants have access to a Webtask container that they can use to deploy their [extensions](https://auth0.com/docs/extensions) and it also can be used to run other applications. In the following steps we will use that container to deploy the Self-Service E-mail Update application.

 > if you don't want to use your Auth0 webtask tenant you can also create a container of your own. Follow the instructions [here](https://webtask.io/cli) and skip this section

1. Access the [Account](https://manage.auth0.com/#/account) > [Webtasks](https://manage.auth0.com/#/account/webtasks) section of your Auth0 tenant.

   <img src='https://cloud.githubusercontent.com/assets/1936786/14945270/01b393ea-0fe4-11e6-8cad-23bf9ec62d55.png' width='800'/> 

2. Follow the first two steps of the page. Be careful with the token since it enables any user to create Webtasks in your container.

# Create the Webtask
Before creating the command make sure you have all the information collected while [preparing the tenant](Prepare your Auth0 tenant)

1. Execute the following command replacing the values of the secrets and the name of the webtask if you want to.
    
    ~~~
    wt create --name *eu* --no-merge --no-parse --prod --secret AUTH0_DOMAIN=**Application Domain** --secret  AUTH0_MANAGEMENT_TOKEN=**JWT Token** --secret AUTH0_CLIENT_ID=**Application Client ID** --secret AUTH0_CLIENT_SECRET=**Application Client Secret** --secret AUTH0_CONNECTION=**Application Connection Name** https://raw.githubusercontent.com/CriGoT/auth0-update-email/standalone/build/bundle.wt.js
    ~~~     

2. Once the command completes it will display the url that you can use to access the application. Copy it removing the ````?webtask_no_cache=1```

    ~~~
    Webtask created

    You can access your webtask at the following url:

    https://webtask.it.auth0.com/api/run/.../eu?webtask_no_cache=1
    ~~~

# Register callback in Auth0

To succesfully run the application there is on additional step. You must register the webtask URL as a callback for the application

1. Login to the [Auth0 Management Portal](https://manage.auth0.com)

2. Navigate to the [Applications](https://manage.auth0.com/#/) section and open the application settings

   <img src='https://cloud.githubusercontent.com/assets/1936786/14945122/15004e56-0fe0-11e6-9ff7-4ebd7fab2c45.png' widht='800' />

3. In the field *Allowed Callback URLs* enter the address displayed after creating the webtask.
   
   <img src='https://cloud.githubusercontent.com/assets/1936786/14945121/14d648cc-0fe0-11e6-9081-99d97b1679c0.png' widht='800' />

4. Scroll down and click **Save Changes**

You can now verify the application is working by browsing the webtask url.