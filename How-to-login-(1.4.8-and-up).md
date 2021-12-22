In the settings there is a section for logging in so you can make replies in-app and download held-for-review comments on refresh for videos you own.

Older versions of YCS has used my own hard-coded credentials but I likely can't get verified as this app is open source and bundling credentials in the code is against the rules. There is also a 100 user cap for unverified apps which my bundled credentials have been filled up already.

If you have previously signed in with my old credentials, remove them and sign back in with your own credentials.

Each user who wishes to sign-in with their account(s) must create their own project and OAuth2 credentials. To make this easier, I am documenting the current steps to do this here:

## Create your OAuth2 credentials

1. Sign into [Google Cloud Console](https://console.cloud.google.com)
2. Create a project. Name it whatever you want, it doesn't matter.
3. Go to the `Library` section of the project and enable the `YouTube Data API v3`
4. Go to the `OAuth consent screen` section of the project and configure
    - Set as External
    - `OAuth consent screen`: Easiest to use the project name in the app name. Use whatever email you wish as support/developer.
    - `Scopes`: Select `.../auth/youtube.force-ssl`. This is a sensitive scope that allows you to retrieve held-for-review comments.
    - `Test users`: Add the email(s) for the accounts you plan to sign in with.
5. Go to the `Credentials` section of the project and `Create credentials` choosing `OAuth client ID`
    - Set as Desktop App
    - Once created, save this client id and secret.

Note, if using an old project you created before, double check that the YouTube API daily quota isn't set as `0` as this means it was disabled due to not being used. You may have to create a new project to get quota again.

## Setup YCS

1. Once you created your credentials, go into the YCS Settings and copy/paste your client id and client secret into the account section.
2. Sign in with your designated test accounts. Copy/paste the refresh token back into the app to complete sign in.
3. If you wish to add more you must add them as test users on the project in the Cloud Console.

