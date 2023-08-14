The content on this page is out of date and will be removed soon.
See the current guidance for this scenario here: https://developer.beyondidentity.com/docs/next/google-identity-platform

## Scenario 
In this walk through, we will add passkey based sign on for Google Identity Platform identities to a Javascript web app using the Firebase SDK. The flow works as follows:  
As shown in the diagram below, the web app will send an OIDC sign on request to the Google Identity Platform, which will then send an OIDC request to Beyond Identity.  
Beyond Identity will authenticate the user via passkey and then issue a token to the Google Identity Platform, which will then verify the Beyond Identity token (the IDP token) and issue a token for the web app to sign on the user.  

![bi_fb_diagram](https://github.com/gobeyondidentity/bi-goog-fb-js-example/assets/103960363/ae368991-7d7d-42a2-adaa-8c01fd27bd7f)  


## What you'll need for this walk through
For this walk through, you'll need the following:
 - Development tools Visual Studio Code (VS Code), node.js and npm, and a module bundler of your choice such as webpack
 - A Google Cloud project that has been [upgraded to Firebase Authentication](https://firebase.google.com/docs/auth/web/openid-connect)
 - A Beyond Identity tenant - you can create one for free [here](https://www.beyondidentity.com/developers/signup).

## Create the Google/Firebase project
>For this walk through, we need a Google/Firebase project.
Per [this guide](https://firebase.google.com/docs/projects/learn-more) on the relationship between Firebase projects and Google Cloud, "When you create a new Firebase project, you're actually creating a Google Cloud project behind the scenes. You can even create a Google Cloud project first, then add Firebase to the project later. "  

Create the project using one of the following methods: 
 - Create a Google Cloud project via the [Google Cloud Identity Platform console](https://console.cloud.google.com/customer-identity), and then add Firebase resources to the project 
 - Create a project directly in the [firebase console](https://console.firebase.google.com/)

For Google projects, ensure you have upgraded the project to Firebase Authentication within Google Identity platform. (see the guidance here: https://firebase.google.com/docs/auth/web/openid-connect).  


## Add a web app to the Google/Firebase project
1. From the firebase console [project overview page](https://console.firebase.google.com/u/0/), click into your project
2. Click Add app and choose Web app
3. Complete creating the new app. The UI will present a web snippet with the rest of the config required. It should look like the example below.  You'll need this for your web app's code, but we'll let you know how to retrieve it later. Still, feel free to save this away in a text file for now.

```
const firebaseConfig = {
   //your firebase web app config here:
   apiKey: "{your_api_key}",
   authDomain: "{your_project_name}.firebaseapp.com",
   projectId: "{your_project_id}",
   storageBucket: "{your_project_id}.appspot.com",
   messagingSenderId: "{your_sender_id}",
   appId: "{your_app_id}"
};
```  

## Configure your Beyond Identity tenant
### Create / log in to your tenant
1) If you haven't already created your Beyond Identity tenant, create one for free [here](https://www.beyondidentity.com/developers/signup).  
2) Once you have your tenant, go ahead and log in . You can access the Beyond Identity admin console for your tenant at [BI admin console US](https://console-us.beyondidentity.com/login) or [BI admin console EU](https://console-eu.beyondidentity.com/login), depending on the region you chose when you signed up. 
> _If you have trouble geting in, try using the same computer and browser as you used when you first signed up._  

### Create a Realm
1. Next, you'll create a new **realm** in your tenant. A realm is just a logical grouping that helps you apply policy later. Create your realm using the guidance [here](https://developer.beyondidentity.com/docs/v1/workflows/realms#create-a-realm-with-the-admin-console).  
2. Once you have your realm, switch to that realm using the the select drop down in the upper left of the console.

### Create Google Identity Platform as an OIDC app
1. Now we'll create an app to represent the example app we're building sign on for. In the left nav of the admin console, select Apps, and then click Add app.  
2. There are two configuration tabs for an app: External Protocol and Authenticator Config.  Fill them out as follows:  
#### External Protocol Tab
| Property | Value | 
| ----------- | ----------- |
| Display Name | any name you choose |
| Protocol | OIDC |
| Client Type | Confidential | 
| PKCE | Disabled | 
| Redirect URIs | You'll get this from Google. It will follow the pattern 'https://{your_google-firebase_project_name}.firebaseapp.com/__/auth/handler'. Feel free to use a placeholder url for now| 
| Token Endpoint Auth Method | Client Secret Basic | 
| Grant Type | Authorization Code | 
| all other options | use the default values for the remaining options |  
#### Authenticator Config Tab
| Property | Value | 
| ----------- | ----------- |
| Configuration Type | Hosted Web |  

Once you've populated all of the above configuration options, click **Submit** to save the new app.  

## Create an OIDC identity provider for Beyond Identity
1. Navigate to your Google/Firebase project's Providers page in either the google or the firebase console:
 - [google cloud identity platform providers](https://console.cloud.google.com/customer-identity/providers)
 - [firebase console](https://console.firebase.google.com/) - click project, then Authentication, then Sign-in method
 
 >Note that in the Google console, CORS authorized domains can be added for your test app. The firebase.app domains as well as "localhost" are there by default, so you should not have to add any values 


2. Click Add New Provider and select the OpenID Connect custom provider.  Choose the following options:  

| Property | Value | 
| ----------- | ----------- |
| Grant type | Code flow |
| Name | Provide any name. Take note of the resulting Provider ID displayed below the input field. It will follow the pattern "oidc.your-provider-name". You will need this for your web app code. |
| Client ID | Copy the Client ID from your BI app's configuration, External Protocol tab |
| Issuer (URL) | Copy the Issuer from your BI app's configuration, External Protocol tab |
| Client secret | Copy the Client Secret from your BI app's configuration, External Protocol tab |  
3. Make a note of the callback URL for the OIDC provider that you just created. You'll need it immediately below. The url pattern should be "https://{your_google-firebase_project_name}.firebaseapp.com/__/auth/handler"  

## Update the Redirect URI for Google/Firebase in Beyond Identity  
1. Return to your Beyond Identity tenant
2. Copy callback URL to your app's Redirect URI, located on the app's External Protocol configuration tab.  

## Create a BI identity and passkey for testing
Using the guidance [here](https://developer.beyondidentity.com/guides/integrate-firebase#create-an-identity), create a new identity and passkey to use for testing your app. Ensure that you create the identity in the same realm as the test app created above.  

## Create the app in VS Code  
At this point, you have completed the configuration steps in Google/Firebase and Beyond Identity. The next step is to create your web app.  
The steps below walk you through the key steps to integrating Google/Firebase auth using Beyond Identity into your app. You can find the complete example app [here](https://github.com/gobeyondidentity/bi-goog-fb-js-example).  

>For these steps I used this helpful Firebase video: https://youtu.be/rQvOAnNvcNQ within the article https://firebase.google.com/docs/web/setup:  


### Download and install development tools
First, make sure you've downloaded and installed the following tools on the development machine:
 - [node.js and npm](https://nodejs.org/en/download/)
 - [VS Code](https://code.visualstudio.com/download)

You can verify that node and npm are installed using the following commands:
```
node -v
npm -v
```  

### Create a new VS Code project and install the Firebase SDK
1. On the development machine, create a new folder for your project.
2. In VS Code, select File -> Open Folder and select your folder
3. In VS Code, open the terminal (View -> Terminal)  
4. In the VS Code terminal, execute the following commands to initialize your package.json file and install the firebase node modules
```
npm init
npm install firebase
npm install firebase-tools
```  

### Create an initial js file with Firebase fundamentals
1. In VS Code at the top level of your app, create folder "src" and then within that folder create file "index.js"
2. At the top of index.js, add the following:
 ```javascript
import { initializeApp } from "firebase/app";
import { getAuth, signInWithRedirect, OAuthProvider, signOut, onAuthStateChanged, getRedirectResult, signInWithCredential } from "firebase/auth";

 const firebaseConfig = {
   //your firebase web app config here:

};

 ```  

 ### Populate your firebase config parameters
  - Within the firebaseConfig object, add the Firebase configuration parameters for your web app
  > You can retrieve the config snippet via the firebase console [project overview page](https://console.firebase.google.com/u/0/) - click into your project - upper left project settings (gear icon) - scroll down in the main panel to Your apps - Web apps  

 ```javascript
import { initializeApp } from "firebase/app";
import { getAuth, signInWithRedirect, OAuthProvider, signOut, onAuthStateChanged, getRedirectResult, signInWithCredential } from "firebase/auth";

//UPDATE THE CONST BELOW WITH YOUR FIREBASE PROJECT CONFIG:
//You can retrieve the config snippet via the firebase console project overview page: https://console.firebase.google.com/u/0/, 
// click into your project, upper left project settings (gear icon),
// scroll down in the main panel to Your apps - Web apps:
const firebaseConfig = {
   //your firebase web app config here:
   apiKey: "{your_api_key}",
   authDomain: "{your_project_name}.firebaseapp.com",
   projectId: "{your_project_id}",
   storageBucket: "{your_project_id}.appspot.com",
   messagingSenderId: "{your_sender_id}",
   appId: "{your_app_id}"
};

 ```  

## Build out the auth flow
The below code snippets show the key pieces of the auth flow for your web app. To see them in context, refer to the [example app](https://github.com/gobeyondidentity/bi-goog-fb-js-example).  

### Initialize Firebase objects
At the entry point to your web app, you'll need to initialize the Firebase objects that the other functions will use. 
```javascript
// Initialize Firebase
const app = initializeApp(firebaseConfig);

//create provider
const provider = new OAuthProvider("oidc.bi-oidc");

//add scope to request email claim
provider.addScope('email');

//create auth object (used for auth functions)
const auth = getAuth(app);

```  
### Add Signin and Signout functions
Next, you'll need signin and signout functions. For signin, there is signin via redirect (signInWithRedirect), popup (signInWithPopup), or directly by providing credentials to the function call (signInWithCredential). The below example shows signin with redirect: 
```javascript
  //initiate signin flow using redirect (vs popup)
  async function signInWithBIRedirect() {
    console.log('signin via redirect...');
  
    await signInWithRedirect(auth, provider);
  
  }
```  
In Firebase, the signin functions have explicit functions to retrieve their results. The below shows a function you can use in your page to retrieve results of a redirect based signin. If no signin has taken place, the function will return null:  

```javascript 
//get results of the 'await signInWithRedirect(auth, provider);' call
//returns null if we are just refreshing the page
//upon returning from a signin via redirect, will return a UserCredential or an error
getRedirectResult(auth).then((result) => {
  if (result) {
    //parse id token
    result.user.getIdTokenResult().then((idTokenResult) => {
      //get id token claims
    }
  }).catch((error) => {
    //handle signin error
  })
```  
Finally, the signout call is straightforward:  
```javascript
  //initiate signout
  function signOutUser() {
    signOut(getAuth());
    statusResult.innerHTML = ``;
  }
```

### Add auth state observer
To keep track of auth state, you can register a function to execute every time the auth state changes. For example, you can update the UI accordingly.
```javascript
  //subscribe to auth state changes
  onAuthStateChanged(auth, authStateObserver);
```

```javascript
//auth state change observer function - this will fire each time auth state changes or page refreshes
async function authStateObserver(user) {
      if (user) {
        //if there is a signed in user in the context:
        
        //show UI elements for signout

        //get information from id token
        let idTokenResult = await user.getIdTokenResult();

        if (idTokenResult) {
          //update UI with id token claims
        }
      } else {
        //show UI elements for signin

      }
  }
  ```

## Download example app
The code snippets above showed you the key JavaScript functions required to add sign in and sign out to your app. For a complete example showing those functions in context, find our example app [here](https://github.com/gobeyondidentity/bi-goog-fb-js-example).  

## Run the example app
Use the following steps in the VS Code terminal to clone the example app, install dependencies, generate client-side code, and execute the app:  
```
git clone https://github.com/sublimezeal/bi-goog-firebase-example.git
cd bi-goog-firebase-example
npm install
.\node_modules\.bin\webpack
serve dist
```  
Then, navigate a browser to http://localhost:3000.  

## Reference: helpful links to key urls used for this guide
[codelab](https://firebase.google.com/codelabs/firebase-web)  
[google oidc doc](https://cloud.google.com/identity-platform/docs/web/oidc)  
[firebase oidc doc](https://firebase.google.com/docs/auth/web/openid-connect)  
[firebase javascript doc](https://firebase.google.com/docs/web/setup)  


