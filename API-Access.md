ATLAS comes with a robust set of Application Programming Interfaces (APIs) that use modern authentication with JSON Web Tokens (JWT).  These APIs leverage the Swagger/OpenAPI standard to allow for easy integration with 3rd party tools.  This article explains how to authenticate, find your token, access the API page for testing, and successfully authenticate and test an API.

After logging into ATLAS, the first step is to find your token.  To do so, click your name in the upper-right corner and select **Manage Service Accounts**.

You will see the following page. Please enter your ATLAS username and password. Then select the number of days this token will be active. This should align with your organization's policies.

**Click Save, and the generated token will be displayed.**

![Create Service Account Token](https://c2labs.blob.core.windows.net/api-atlas-wiki/service-account-creation.png)

**NOTE 1:** _This is your ONLY chance to copy this token. If you misplace it or do not copy it, you are **UNABLE** to retrieve it later._

**NOTE 2:** _Copy and paste this token as you will need it for the later steps, including the word **Bearer**._

The next step is to access the Swagger API documentation.  This is available in ATLAS (in the top right corner of the menu) under Your Name->APIs.  

![ATLAS API Link](https://c2labs.blob.core.windows.net/api-atlas-wiki/help.PNG)

Now that you have copied your token from local storage, you need to authorize access by providing the bearer token.  Click the "Authorize" button from the Swagger API page to enter your token:

![Swagger Authorize Button](https://c2labs.blob.core.windows.net/api-atlas-wiki/Swagger-Authorize.PNG)

**NOTE:** _You will only have access to the APIs that are available to your role(s) within ATLAS.  If you access modules that are not available to you in the UI, they will also be inaccessible via API._

In the value field, paste the token. Ensure the word `Bearer ` precedes it.  You **must** prefix the token with Bearer and add one space or the authorization will fail.

![Bearer token](https://c2labs.blob.core.windows.net/api-atlas-wiki/Bearer.PNG)

After you authorize, close the window (do not click the logout button).  The token will be valid for the length of time you specified when you created it. You will then need to create and re-authorize with a new token.  Once authorized you can test an API as follows (just pick one to test out):

![API Test](https://c2labs.blob.core.windows.net/api-atlas-wiki/test.PNG)

Click the Execute button to call the API and set the response type to `application\json`.  If successful, you should get a 200 response code, example JSON of what the API returns, the API URL to call, and an example CURL command.  