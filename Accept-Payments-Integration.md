# Accept Payments Integration

A [Postman](https://god.gw.postman.com/run-collection/26779181-1d6e0d10-6801-491e-a507-eae59c689c81?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D26779181-1d6e0d10-6801-491e-a507-eae59c689c81%26entityType%3Dcollection%26workspaceId%3Ddc9c22f1-d88f-417d-8a88-662dba528689#?env%5BMastercard%20Open%20Banking%20EU%20Environment%20-%20Demo%5D=W3sia2V5IjoiYmFzZV91cmwiLCJ2YWx1ZSI6Imh0dHBzOi8vYXBpLXNhbmRib3guYWlpYS5ldSIsImVuYWJsZWQiOnRydWUsInR5cGUiOiJ0ZXh0Iiwic2Vzc2lvblZhbHVlIjoiaHR0cHM6Ly9hcGktc2FuZGJveC5haWlhLmV1Iiwic2Vzc2lvbkluZGV4IjowfSx7ImtleSI6ImNsaWVudF9pZCIsInZhbHVlIjoiIiwiZW5hYmxlZCI6dHJ1ZSwidHlwZSI6InRleHQiLCJzZXNzaW9uVmFsdWUiOiIiLCJzZXNzaW9uSW5kZXgiOjF9LHsia2V5IjoiY2xpZW50X3NlY3JldCIsInZhbHVlIjoiIiwiZW5hYmxlZCI6dHJ1ZSwidHlwZSI6InRleHQiLCJzZXNzaW9uVmFsdWUiOiIiLCJzZXNzaW9uSW5kZXgiOjJ9LHsia2V5IjoiY2xpZW50X3JlZGlyZWN0X3VyaSIsInZhbHVlIjoiIiwiZW5hYmxlZCI6dHJ1ZSwidHlwZSI6InRleHQiLCJzZXNzaW9uVmFsdWUiOiIiLCJzZXNzaW9uSW5kZXgiOjN9XQ==) Collection and an [Environment](https://learning.getpostman.com/docs/postman/environments_and_globals/manage_environments/) opens in a new tab is available so you can explore details of Aiia Pay with minimum setup.

## Create New Account in [Aiia - Login](https://app.aiia.eu/#/hub/login)

### Copied Running the Collection

Follow these steps to set up and run the Postman collection:

1. **Start by pressing the “run in Postman” button.**
    - This will guide you to create a Postman account and let you use the Postman collection.

2. **Click the button to open in a new tab.**

3. **Importing the Collection**
    - The collection should be imported into Postman now. You can verify this by clicking on **Collections** in Postman and checking whether you have a collection named **Mastercard Open Banking EU - Demo**.
    - If it is not there, try importing it again while running Postman beforehand. Note that sometimes it might not be imported if Postman was closed before.

4. **Importing the Environment**
    - An environment called **Mastercard Open Banking EU Environment - Demo** is also imported.
    - You can switch to it by clicking on the drop-down in the top left of the Postman window and selecting the environment with the aforementioned name.
![Environment](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Environment1.jpg)

**Disable Automatically Follow Redirects**
    - Go to the Postman settings page to do this.

6. **Make the First Request to OAuth2 Connect**
    - The response will be a 302 redirect.
    - Go to the response view at the bottom, click on the **Headers** tab, copy the URL in the **Location** header tab and navigate to it in the browser. This will start the Connect Flow.
    - When complete, you will be redirected to your configured redirect URL with a query parameter called `code`, see example below, you need the code in the next step.


### Additional Steps

#### Step 1: Get an API Key

As an integrator, you need to register for Aiia Pay through the Developer Portal and acquire a **ClientId** and **Client Secret**. The detailed flow is described in the step **Get your credentials** of the [Getting started guide.](https://developer.mastercard.com/open-banking-europe/documentation/unlicensed/aiia-pay/accept-payments/quickstart/) You only need the **ClientId** and **Client Secret** to continue to the next step.

#### Step 2: Onboard a Payment Destination

- Follow the instructions provided in the Aiia Pay documentation to onboard a payment destination.
## Initialize

### GET /v1/oauth/connect

| Method | Endpoint               | Description                   |
|--------|-------------------------|------------------------------|
| GET    | /v1/oauth/connect       | Initialize OAuth2 connection |

![Connect](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Connect.jpg)

Copy that URL and hit on browser After that open one window 

![Open_Banking](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Open_Banking.jpg)

![Choose_Bank](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Choose_Bank.jpg)

![Choose_Bank](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Demo_Bank.jpg)

![Select_Account](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Select_Account.jpg)

![Select_Accounts](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Select_Accounts.jpg)

![email](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/email.jpg)

![Verify_email](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Verify_email.jpg)

![Sucessful_Onboarding](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Sucessful_Onboarding.jpg)

![code](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/code.jpg)

### Copy that URL one and do separate the code ex. 

https://oauth.pstmn.io/v1/browser-callback?code=ygAAAAVDaXBoZXJ0ZXh0AJAAAAAAlBglr4g8QThwrl7WmStWjSjgERzcsptVCVVeS0DtWtJNCaD5%2B8XfLrC6FN21CDL2h0lqFlTx7yT0AlyvMp5mXrBJ3uWMZWhst6CerCEF5mzElEDQoXpFOYYjfY6WjN7Cy7FtrFy%2Fm22eBMfcmxyjNYuA%2FbQbMT9AFZuZyE80C8QYsghvk3p%2BD9zNBIAA8IQXBUl2ABAAAAAAsea1XLFg9DkUe5pKy0AUqhBLZXlJZAAAAAAAAA%3D%3D&consentId=02bf2a7a-a601-49e0-9cf4-6da77903ae81

Take that code and decode that code from [here](https://www.urldecoder.org/)

![decode](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/decode.jpg)

### Copy that decode code and paste it  here  till “==” operator  

ygAAAAVDaXBoZXJ0ZXh0AJAAAAAAlBglr4g8QThwrl7WmStWjSjgERzcsptVCVVeS0DtWtJNCaD5+8XfLrC6FN21CDL2h0lqFlTx7yT0AlyvMp5mXrBJ3uWMZWhst6CerCEF5mzElEDQoXpFOYYjfY6WjN7Cy7FtrFy/m22eBMfcmxyjNYuA/bQbMT9AFZuZyE80C8QYsghvk3p+D9zNBIAA8IQXBUl2ABAAAAAAsea1XLFg9DkUe5pKy0AUqhBLZXlJZAAAAAAAAA==    

get that code and paste in body "code":"---"

![code_exchange](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/code_exchange.jpg)

After that send the request. 

![code_exchange1](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/code_Exchange1.jpg)

After that you we required some details from account for creating the accept payment.

![List_Accounts](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/List_Accounts.jpg)

![Create_Accept_Payment](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Create_Accept_Payment.jpg)

We required destinationId From account details.  
And get redirectUrl from aiia portal.

![redirect_url](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/redirect_url.jpg)


## Request a Payment

After the initial onboarding, you are ready to start creating payments using the **Create Accept Payment** endpoint.

| Parameter     | Description                                                                                                                                             |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------|
| amount        | The payment amount in the specified currency.                                                                                                           |
| currency      | The payment currency. 3 char ISO 4217 currency code.                                                                                                    |
| destinationId | The Destination ID that will receive the payment.                                                                                                       |
| reference     | A reference contains a string that allows the Payer and the payee to uniquely identify the payment. The interpretation of the reference field depends on which scheme was chosen. For some schemes, it is a freestyle transaction text, for others, it needs to follow a specific format. |


![Create_Accept_Payment_Response](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Create_Accept_Payment_Response.jpg)

After successfully creating a payment, Aiia Pay will reply with: 

A payment authorization link, which will be used in the next step. 

A payment id, which can be used to get the payment status.

![Payment](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Payment.jpg)

![Select_Bank_For_Pay](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Select_Bank_For_Pay.jpg)

![Test Bank](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Test_Bank.jpg)

![Payment_sucessful](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Payment_sucessful.jpg)

![PaymentID](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/PaymentID.jpg)

### After that take that payment id and check the payment status.

![Get_Payment_Status](https://github.com/vishalnan/test/blob/main/Accept%20Payments%20integration/Get_Payment_Status.jpg)

After that you give the one response  
Ex.
```json
{
    "destinationId": "5b0d365a-b502-4609-9d5a-40c7be033e2e",
    "schemeId": "DanishDomesticCreditTransfer",
    "amount": 100.0,
    "currency": "DKK",
    "createdAt": "2024-05-30T10:18:06.885507100Z",
    "id": "20240530.4z6gw49ewjyrucs4q4dgjcmbey",
    "reference": "1234567890",
    "identifier": null,
    "endToEndReference": null,
    "sourceAccount": null,
    "status": {
        "code": "Initiated",
        "lastUpdated": "2024-05-30T10:21:49.7181676+00:00",
        "events": [
            {
                "code": "Requested",
                "timestamp": "2024-05-30T10:18:06.932949500Z"
            },
            {
                "code": "Authorized",
                "timestamp": "2024-05-30T10:21:33.415112700Z"
            },
            {
                "code": "Initiated",
                "timestamp": "2024-05-30T10:21:50.123476200Z"
            }
        ],
        "details": {
            "reason": "Initiated",
            "description": "The payment initiation was accepted by the bank.",
            "messageToPayer": "You have successfully authorized the payment."
        }
    },
    "date": null
}
```
