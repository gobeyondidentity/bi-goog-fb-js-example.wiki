## Scenario 
In this walk through, we will add passkey based sign on for Google Identity Platform identities to a Javascript web app using the Firebase SDK. The flow works as follows:  
As shown in the diagram below, the web app will send an OIDC sign on request to the Google Identity Platform, which will then send an OIDC request to Beyond Identity.  
Beyond Identity will authenticate the user via passkey and then issue a token to the Google Identity Platform, which will then verify the Beyond Identity token (the IDP token) and issue a token for the web app to sign on the user.  

![bi_fb_diagram](https://github.com/gobeyondidentity/bi-goog-fb-js-example/assets/103960363/ae368991-7d7d-42a2-adaa-8c01fd27bd7f)  


