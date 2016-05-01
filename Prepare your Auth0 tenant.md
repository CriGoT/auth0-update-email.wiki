Steps required to setup the application in your Auth0 tenant

# Create the Application

1. Login to the [Auth0 Management Portal](https://manage.auth0.com)

2. If you already have an application created that you want to use open the application settings an skip to step 6.

3. In the [Dashboard](https://manage.auth0.com/#/) click the **New Application** button

   <img src='https://cloud.githubusercontent.com/assets/1936786/14944698/ea3cf07e-0fd1-11e6-8ca0-1021bda1aade.png' width='800' /> 

4. Enter the name of the application *Self-Service E-mail Update* and then click 

   <img src='https://cloud.githubusercontent.com/assets/1936786/14944718/5a42eb76-0fd2-11e6-8fa5-0395c6cc2234.png'  width='400' />

5. In the new application page navigate to the **Settings** section.

   <img src='https://cloud.githubusercontent.com/assets/1936786/14944745/aab7e7ae-0fd3-11e6-83c2-b684e21732e3.png' width='600' />

6. In this section copy the following values to use them in the application:
     - Domain
     - Client ID
     - Client Secret
   
   <img src='https://cloud.githubusercontent.com/assets/1936786/14944767/8a0e5172-0fd4-11e6-91e8-7bbc6bad8c7a.png' width='600' />
   
   After copying the values click on **Connections**

7. In this section make sure that the *Database Connection* your users are registered in is enabled. Additionally copy the name of the connection as dsplayed in the list
   
   <img src='https://cloud.githubusercontent.com/assets/1936786/14944784/1e5e656a-0fd5-11e6-841b-e97607b9a6e7.png' width='600' />

# Obtain the JWT Token

You can find a detailed explanation about the tokens in this [article](https://auth0.com/docs/api/v2/tokens). If you want to follow these instructions consider that the application needs access to the following operations:

 - [List or search users](https://auth0.com/docs/api/v2#!/Users/get_users)
 - [Update a user](https://auth0.com/docs/api/v2#!/Users/patch_users_by_id)
 - [E-Mail verification job](https://auth0.com/docs/api/v2#!/Jobs/post_verification_email)

In case you cannot access the [article](https://auth0.com/docs/api/v2/tokens). Here are the detailed steps to create the required token

1. Connect to the [Management API Documentation site](https://auth0.com/docs/api/v2).

2. Verifiy that you are logged in by checking the header. If you see the button *Login* click it and after completing the login navigate back to the page you should see the *Open Dashboard* button.

   <img src='https://cloud.githubusercontent.com/assets/1936786/14944897/4d6f09ce-0fd8-11e6-996c-442d8b8f1f15.png' width='800' />

3. On the left side look for the *Token Generator* section. Under *Scopes* click on **entity** and select *users*, then click on **action** and select *read*, finally click the **->** (arrow) button.

   <img src='https://cloud.githubusercontent.com/assets/1936786/14944920/45a2d6b6-0fd9-11e6-842e-e72ad0d4476c.png' width='800' />

   You should see that a tag *read:users* appears and that at the top of the section a token is displayed.
   
   <img src='https://cloud.githubusercontent.com/assets/1936786/14944986/8f81887a-0fdb-11e6-9e4c-64148fde115a.png' />   
   
4. Repeat the previous steps for **entity** *users* and **action** *update*. Verify that you see both scopes listed.

   <img src='https://cloud.githubusercontent.com/assets/1936786/14944985/8f7d06d8-0fdb-11e6-9274-22dea943339a.png' />   

5. Copy the generated token.

You are now ready to deploy the application.
   