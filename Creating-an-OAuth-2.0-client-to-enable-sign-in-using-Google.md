To allow sign-in using Google, we need to first create an OAuth 2.0 client in Google's API console. 

Here are the steps to create an OAuth 2.0 client and obtain its client ID and client secret that can be provided to Wassup to enable sign-in using Google.

&nbsp;

1. Navigate to Google API console and create a new project - https://console.developers.google.com/projectcreate.

    ![01  New Project – Google API Console](https://user-images.githubusercontent.com/876195/71775423-cedeb580-2fa6-11ea-9abc-3b70f7382b9c.png)

2. Go to the `Credentials` link under the sidebar by ensuring that we have selected the right project that we just created in the above step. Click on the `Create Credentials` link at the top.

    <img width="1256" alt="02  Credentials – APIs   Services – wassup – Google API Console" src="https://user-images.githubusercontent.com/876195/71775371-f41ef400-2fa5-11ea-9112-38f7842f9ace.png">

3. Select `OAuth client ID` from the dropdown menu.

    <img width="1375" alt="03  Credentials – APIs   Services – wassup – Google API Console" src="https://user-images.githubusercontent.com/876195/71775372-f4b78a80-2fa5-11ea-8a2c-e436f3fffa55.png">

4. Enter the necessary details. Here's how client configurations would look like at the end. Make sure to enter the appropriate redirect URI(s).

    <img width="1601" alt="04  Client ID for Web a… – APIs   Services – wassup – Google API Console" src="https://user-images.githubusercontent.com/876195/71775373-f4b78a80-2fa5-11ea-8e90-8abcc50602ad.png">

5. Set the environment variables `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `GOOGLE_REDIRECT_URI` (in the `.env` file) accordingly with the values obtained for `Client ID` and `Client secret` from the above step.