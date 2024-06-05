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
## NOTE:
A code can only be used once and expires after one minute.
The response contains an accessToken and loginToken. Refer to Authentication – [Login flows](https://developer.mastercard.com/open-banking-europe/documentation/licensed/aiia-enterprise/connect/login-flows/) to read more about the response details.

Here is an example of a successful response:

```json
{
  "session": {
      "expires": "2019-01-24T08:35:21.939+00:00",
      "accessToken": "mgAAAAVDaXBoZXJ0ZXh0AGAAAAAALSNU1nfT+gOvGFAtSZHhwgdL++Dnq0981PFQV35o3dAImrq42gAdRmlLcbwgCOTxR7FPkosg4STr0+u+K2H7DNVwZLYD5s//I4S++1YW4bZQ49u6d+27g2CLWLxsYI2jBUl2ABAAAAAABrc/TGEcdOqFb5vLVhvVbRBLZXlJZAAAAAAAAA=="
  },
  "login": {
      "providerId": "DemoBank",
      "expires": "2019-07-26T08:25:24.3904945Z",
      "loginToken": "-ELT2-CgQAAAVDaXBoZXJ0ZXh0ANADAAAAC6nGeeNX3WTJ/laeqzFXLqAXI9kQk0qOHhYlOjGlh3z/OSIgyztxt0Gam8aLCWkeKlr3PExieK2rxvIwiTuMsONqcglFJ3UilNU9jey4QFeGTPAOZ+b7b/U7t5pRGC6HIGSeMnMkLa1eOkICzWBK3yWGdQ2iAtJAz6XtL6R+X+BHWihiTi1jKTThGtJftZj386wTIjECB9rqurJ/MSsOGLw3LH2neQr0hvd+EC+r8SjMcj62tCANV5qJu/SCASE+8M+nqIDwicXBv19BeZ0mlGZrynmw1Tswf56ZM8QcG6NIFBr4W3WQH4s2dxxtCeod8SA02BkRmEo1BOSGB+KTj3Uo0dF2jACWuHhrdCgWwlkW+Gf0CHqYQ9SPxyQpyMyAXAVHmA3744XelyZ37xK6elCweAFsXI6kg2LginiOLBf05Vgj3qyRZbZKqNMubLiZLt+pd3xsoE+Ye4419I5TQ7UhJWvBBB44+8KqeFDbf39vuMZYr/cBzypOUzY28w8NiHI4QrkUIvjJr932Bkm+Iquc5VsVFIoxHGhd44bHe9TGUG5SJw6oj/NH8lI/8Jjz1Ub7tx6QH1kAF6Ak25+Kp6eZEmiBR6WRw77Br8DX6AEhTVCZjXHTH6k5z5Kj0qf+KbGjrosfm84t93V286bWhPRVh+SEVbYYtnQEoFBNfe6JcEcQCdcdkt/Nr1uqDLUk+AnocOXZN3keX9hMOwlWi6M7k/CLS4XtsyXoah5W881V3fpYf1oXwc2e6uvOTOw2XvM8ZGu1tdethK/FVNN0E9xEGoeCmEczD1gTp7d6XPBYYXX8aLYbmc9iBtnda63XevC5LDMzccAd0pJlDN/1HQ1G9CFrQVboGbG+7UpA2+E30NY4/ijnKrFYhuu6RQqSZ4w0mKEkhsN75oIvnUFJVNW4WWQQmaGlyYkYKoVwyevBJoIma6ni9guPZ6OY60+ZZbPS0IM3/A7b1i9IHMddS413ZZF+iHgB5zq9fkuq+uMQRPVCmjty22DdcVSpg6egDrj/3Y+jUl0tRehYF7tS4cwmzpQX/1DHmQs/IygxTrHoy8V0THHOFnRnWL+CeTU3pYkVRQ6GdZMzB4p3uc50nDIH4jbtyh19Yh8urDc8zlBFBjbKi/0rN9AiYTr1/PPD7WcXhqTQ6fJBk4QKlA5BbuOtXitW9PlRD5fwzL6I5HjDDlG5EZ0BHWu/8MvuLwUXUetJdexh9xYJdeCLWc4PM2IevRYVkOI1BQZok02pKinlAPnLnViPefJPA0CYfmqwOGJnpcYsh6Tb309NCjYhZwVJdgAQAAAAAN+tbV+1TCiMlNggDuoGm8UQS2V5SWQAAAAAAAA=",
      "supportsUnattended": true,
      "label": "DemoBank 1/24/2019 8:25:24 AM",
      "subjectId": "19fbe4ec7edfc9608c9a289950700d1113b12d299ea7daeaccb3aab4b71265c0"
  },
  "providerId": "DemoBank"
}
```
Take note of the accessToken. It is used in the next step to get a list of all accounts that the end-user has with the selected provider.

**Step 5**:
The user’s account data can be accessed using the accessToken. Unattended logins can also be performed using the loginToken.
Here is an example of how to fetch the user’s accounts:

```bash
curl https://api.nordicapigateway.com/v2/accounts \
  -H 'X-Client-Id: <CLIENT_ID>' \
  -H 'X-Client-Secret: <CLIENT_SECRET>' \
  -H 'Authorization: Bearer <ACCESS_TOKEN>'
```

This endpoint produces a response that contains an overview of the end-user’s account with that provider. Refer to [Accounts Information](https://developer.mastercard.com/open-banking-europe/documentation/licensed/aiia-enterprise/accounts/account-information/) for more details.
```json
{
  "accounts": [
    {
      "id": "nLyutqfV0vy0hIRIop6tCjEGzyePS2zn7QYv-JVOv0Q.0",
      "providerId": "TestDataBank1",
      "name": "Checking Account",
      "number": {
        "bbanType": "DK",
        "bban": "0001-204386946",
        "iban": "DK00000000000001204386946",
        "card": null,
        "bbanParsed": {
          "bankCode": "0001",
          "accountNumber": "204386946"
        }
      },
      "bookedBalance": {
        "value": -10880.26,
        "currency": "DKK"
      },
      "availableBalance": null,
      "type": "Consumption",
      "features": {
        "queryable": true,
        "psdPaymentAccount": true,
        "paymentFrom": true,
        "paymentTo": true
      }
    },
    {
      "id": "T6t4Pk9uNDgiz7JCKcK3vis9dR3wH3-hR5bacmgHFBw.1",
      "providerId": "TestDataBank1",
      "name": "Direct Debit",
      "number": {
        "bbanType": "DK",
        "bban": "0001-245787654",
        "iban": "DK00000000000001245787654",
        "card": null,
        "bbanParsed": {
          "bankCode": "0001",
          "accountNumber": "245787654"
        }
      },
      "bookedBalance": {
        "value": 614.03,
        "currency": "DKK"
      },
      "availableBalance": null,
      "type": "Consumption",
      "features": {
        "queryable": true,
        "psdPaymentAccount": true,
        "paymentFrom": true,
        "paymentTo": true
      }
    }
  ],
  "pagingToken": null
}
```


A payment can be started with the majority of banks in [supported markets.](https://developer.mastercard.com/open-banking-europe/documentation/licensed/aiia-enterprise/production/supported-providers/)

Our payments product enables you or your customers to receive payments from a consumer (for example, accept a payment made directly from a bank account in a webshop). Refer to the [Payments Initiation](https://developer.mastercard.com/open-banking-europe/documentation/licensed/aiia-enterprise/payments/payment-initiation/) guide for information on how to receive payments.

It is easy to get started making payments with our API. Details on how to make your first payment in four simple steps are shown below.
A test payment can be set up in one of our test banks. It only requires you to sign up to our Developer Portal and start making http requests.
1. Sign up to our Developer Portal and create an app

Go to [portal.aiia.euopens](https://portal.aiia.eu/#/home) in a new tab and click on the sign-up tab. Once you are signed up, navigate to the app’s page and create an Aiia Enterprise app.
The client ID and client secret is located on the details page of the app. They are marked in the screenshot below:
![App](https://github.com/vishalnan/test/blob/main/Payment%20Initiation%20Service%20Provider/Create_App.jpg)

2. Request your first payment
You can begin your first payment when you have your client ID and client secret. The payment you are about to make will guide the Payer through a payment flow, where the bank and account is chosen. Insert your client ID and client secret in the snippet below and copy it into your terminal:

**Create payment**

| Method | Endpoint                                      | Description                           |
| ------ | --------------------------------------------- | ------------------------------------- |
| POST   | `/v1/payments/create`                         |  Create Payment                       |

```bash
curl -X POST \
  https://api.nordicapigateway.com/v1/payments/create \
  -H 'Content-Type: application/json' \
  -H 'X-Client-Id: <CLIENT_ID>' \
  -H 'X-Client-Secret: <CLIENT_SECRET>' \
  -d '{
        "redirectUrl": "https://yourredirecturl.com",
        "language": "en",
        "userHash": "test-user-hash",
        "request": {
            "paymentMethod": {
                "type": "Domestic"
            },
            "message": "This is the text that appears to the receiver",
            "transactionText": "This is the text that will appear in the payers own bank",
            "destination": {
                "name": "Payment Receiverson",
                "iban": {
                    "ibanNumber": "FI9520000123456789"
                }
            },
            "amount": {
                "value": 1.00,
                "currency": "EUR"
            },
            "execution": {
                "type": "Instant"
            }
        }
      }'
```
To understand all details of creating a [payment request](https://developer.mastercard.com/open-banking-europe/documentation/licensed/aiia-enterprise/payments/requesting-payments/) refer to the payment request section.

3. **Authorise the payment**
The payment request that you initiated above returns a response body that contains a redirect URL and a payment ID:

```json
{
  "redirectUrl": "https://api.nordicapigateway.com/v1/payments/start?startToken=ugAAAAVDaXBoZXJ0ZXh0AIAAAAAAhDuLI4%2Fm6f8FUGRIpPSMCwP5hB1Aykvr4AKLKjGU03zzdYtdb1%2BFA1muVTMlCKssCfKMFmHsmnaeZ1tQ1Sevc%2Bx31CvyC5ALiltUehdevpc3zlhcIh8DSSzHXbJRP1PTGtbhTzwBu9m7Y2zMUtEaSaZQBpk%2FiGk0AjqwngCohQUFSXYAEAAAAACmRQHuI2P2D8%2Bthiu0dIZkEEtleUlkAAAAAAAA&paymentId=153fb3b0-52ec-4fdc-896e-3e67f21fdfad",
  "paymentId": "153fb3b0-52ec-4fdc-896e-3e67f21fdfad"
}
```

Copy and paste the redirect URL into your browser and walk through the payments flow.
Note:Choose the bank “Test bank with data #14 EUR”, as this is a EURO account and you chose to make a EUR payment. Type anything in the fields of username and password. Once you reach the screen where you have to confirm payment, type six random characters.

**4. What is the status of my payment?**
You also received a payment ID in the request body that uniquely identifies the payment you have started. You need this ID when querying the payment status.
Refresh payment status
| Method | Endpoint                                      | Description                           |
| ------ | --------------------------------------------- | ------------------------------------- |
| POST   | `/v1/payments/{paymentId}/refresh-status`     |  Refresh Payment Status               |

```bash
curl -X POST \
  https://api.nordicapigateway.com/v1/payments/{paymentId}/refresh-status \
  -H 'Content-Type: application/json' \
  -H 'X-Client-Id: <CLIENT_ID>' \
  -H 'X-Client-Secret: <CLIENT_SECRET>' \
  -d '{}'
```
The response will show you what status your payment is in:

```json
{ 
   "payment": { 
      "paymentId": "55d68cb8-0bf7-4e12-a78e-70ba1f47a084",
      "userHash": "test-user-hash",
      "providerId": "TestDataBank14",
      "request": { 
         "sourceAccountId": "81U1EZ8hqrV4nkYI9-VQxSlL_obbdLqxvZgIbw1Ou5A.73213de47f4a",
         "destination": { 
            "bban": null,
            "iban": { 
               "ibanNumber": "FI9520000123456789"
            },
            "ownAccount": null,
            "name": "Payment Receiverson"
         },
         "amount": { 
            "value": 1.0,
            "currency": "EUR"
         },
         "execution": { 
            "type": "Instant",
            "date": null
         },
         "message": "This is the text that appears to the receiver",
         "transactionText": "This is the text that will appear in the payers own bank",
         "endToEndId": null,
         "reference": null,
         "identifiers": null
      },
      "status": { 
         "terminal": true,
         "code": "Succeeded",
         "lastUpdated": "2019-12-04T14:10:47.4687221+00:00",
         "details": null
      },
      "state": "Succeeded",
      "created": "2019-12-04T14:10:13+00:00",
      "source": { 
         "bban": { 
            "bankCode": "0013",
            "accountNumber": "110127523"
         },
         "iban": null,
         "ownAccount": null,
         "name": null
      },
      "execution": { 
         "type": "Instant",
         "date": null,
         "fee": "Unknown",
         "feeAmount": null
      },
      "message": "This is the text that appears to the receiver",
      "transactionText": "This is the text that will appear in the payers own bank",
      "identifiers": { 

      }
   }
}
```

The response shows that in this case the payment has been successfully executed by the ASPSP.

