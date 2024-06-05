## Get your Credentials

1. **Open a browser** and go to our [Developer Portal](https://auth-portal.aiia.eu/login?state=hKFo2SAxckxtWHg4NWRsLUYzUWx1YlRuLTZuYmkzQXAxN3piOaFupWxvZ2luo3RpZNkgdjk1T1pzQVBzMVF3c3NTQV83SUdNOGR4QlAyN0JzWmKjY2lk2SBtQ3VlRFd0QUxMSURKS21CMkhPaFYwdWZzNU0xQ1FmUw&client=mCueDWtALLIDJKmB2HOhV0ufs5M1CQfS&protocol=oauth2&scope=openid%20profile%20email&audience=nag-portal-api&redirect_uri=https%3A%2F%2Fportal.aiia.eu%2F%23%2Fcallback&response_type=code&response_mode=query&nonce=eDN%2BWTRFRE5vbzJ%2BZWYxNTdsLldpamFpS2k1UFo5Zk5TNzF1TFdLWS5sQg%3D%3D&code_challenge=DHWRLMBKu1zC9Xrha8I2o2s_kjc9iQIcRXIDUERHv2o&code_challenge_method=S256&auth0Client=eyJuYW1lIjoiQGF1dGgwL2F1dGgwLWFuZ3VsYXIiLCJ2ZXJzaW9uIjoiMi4wLjAiLCJlbnYiOnsiYW5ndWxhci9jb3JlIjoiMTQuMS4zIn19).
2. Click on the **Sign up (or login)** button.
3. **Log in to your account.** If you do not have an account, click **Sign up** and create one for free.
4. Click on **Apps**, then the **Create new app** button.
5. **Take note of your Client ID and Client Secret.**

![Login Page](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Log_In.jpg)

6. **After Login You need to Create Client secrets.**
   - Client secrets are unique identifiers used to authenticate users, developers, or calling programs to an API.

![Client_Secrets](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Client_Secrets.jpg)

7. **Create Your Own Redirect URLs:**
   - Redirect URLs are the locations where the API will send the user once authentication is complete.
   - Configure your redirect URLs to handle the authentication responses from the API.

![Redirect_URL](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Redirect_URL.jpg)

## Connect your First User

**Step 1**
Find your Client ID and Client Secret. If you cannot find it, [go to our Apps page](https://portal.aiia.eu/#/home) in our Developer portal. Select the app you want to use and copy the Client ID and key.

**Step 2**
Begin your first [Supervised Login](https://developer.mastercard.com/open-banking-europe/documentation/licensed/aiia-enterprise/connect/supervised/)
Start a supervised login

Save this curl command in one txt file 
Also entered all details like Client-Id, -Client-Secret & redirectUrl

| Method | Endpoint                                      | Description                           |
| ------ | --------------------------------------------- | ------------------------------------- |
| POST   | `/v1/authentication/initialize`               | Initialize authentication process     |

Request Headers:

| Header          | Value          |
| --------------- | -------------- |
| Content-Type    | application/json |
| X-Client-Id     | `<CLIENT_ID>`  |
| X-Client-Secret | `<CLIENT_SECRET>` |

```bash
curl -X POST \
  https://api.nordicapigateway.com/v1/authentication/initialize \
  -H 'Content-Type: application/json' \
  -H 'X-Client-Id: <CLIENT_ID>' \
  -H 'X-Client-Secret: <CLIENT_SECRET>' \
  -d '{
        "userHash": "test-user-id", 
        "redirectUrl": "https://portal.aiia.eu/demo/redirect"
      }'
```

## After adding all details then go to the postman follow the steps 
![Import](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Import.jpg)
![Select](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Select_File.jpg)
![Send](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Send.jpg)
![Auth_URL](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/auth_url.jpg)

The response contains authUrl, which redirects to the Supervised login flow.
copy the auth_url and paste on browser hit the URL.

**Step 3**: Log in to Test Bank with data #1 DKK

1. Open the Test Bank login page.
2. Enter any username.
3. Enter any numeric password (e.g., 1234).
4. Click on the "Log in" or "Sign in" button to proceed.

The Test Bank system will accept any username and any numeric password for logging in.
![Choose_Bank](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Choose_Bank.jpg)
![Choose_Bank](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Connect_Bank.jpg)

After completing the login, you will be redirected to the provided redirectUrl with a code that you will use in the next step.

![Code](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/code.jpg)
 
Here is an example of a redirectUrl:
https://oauth.pstmn.io/v1/browser-callback?code=ygAAAAVDaXBoZXJ0ZXh0AJAAAAAAPbzfEEb6_8hB20MKaYCq3I55pGC9mfxulex_6jH6YoXmzTtMDton_sVF7luPCIllM8K5U8zf5ZOFZRlOfO1T7YDzwqGMSLQWf3TD_FZuy3Me6RHoA2YorX_aM99QfxuGctEOsRSmwhn-4W62ouqeD71zdDqUL3Av92kNRFR9BckEt37fvNqftNgZwemI2McqBUl2ABAAAAAANo7fpvGMdSZFbbPkCZy7ARBLZXlJZAAAAAAAAA
Take note of the code, as It is used in the next step to get session and login tokens.

**Step 4**:
Use the code from Step 3 to get tokens for the user:
Get tokens after supervised login

| Method | Endpoint                                      | Description                           |
| ------ | --------------------------------------------- | ------------------------------------- |
| POST   | `/v1/authentication/tokens`                   |  login tokens process                 |


Same thing you copy curl command and create one file then import the file in postman Send the request 

```bash
curl -X POST \
  https://api.nordicapigateway.com/v1/authentication/tokens \
  -H 'Content-Type: application/json' \
  -H 'X-Client-Id: <CLIENT_ID>' \
  -H 'X-Client-Secret: <CLIENT_SECRET>' \
  -d '{
        "code": "<CODE>"
      }'
```
