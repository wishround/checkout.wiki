![Wishround Logo](https://az798174.vo.msecnd.net/mainprodcdn/a148fa6be0e946d596e572fce0f31eaa3f40d5511a9540bfa11ed5dc62baa22f.png)

#Contents
1. [Connecting a Partner to the Service](#connecting-a-partner-to-the-service)  
1. [Use Case WorkflowPayment Form Parameters Description](#use-case-workflow)  
1. [Payment Form Parameters Description](#payment-form-parameters-description)  
1. [List of Checkout API parameters](#list-of-checkout-api-parameters)  
1. [Payment Request Signature Forming Algorithm](#payment-request-signature-forming-algorithm)  
1. [Example of the Payment Form](#example-of-the-payment-form)  
1. [IMPORTANT Remarks](#important-remarks-heavy_exclamation_mark)  
1. [Error Codes (FORM)](#error-codes-form)  
1. [API Methods](#api-methods)  
1. [The Payment Status Check](#the-payment-status-check)  
1. [Debugging](#debugging)    

### Connecting a Partner to the Service

This document explains how to connect a Partner (Site or Payment Gateway) to the Wishround Service.  
The service **pay.wishround.com** is used to receive payments for goods by means of amounts accumulated in the wallet at the **Wishround** service. To receive a payment, a partner must be registered in the system, obtain a unique ID and a secret key.

To register, please send the request to [support@wishround.com](mailto:support@wishround.com). The request will be reviewed and if approved, the response letter is sent to the Partner with a unique ID to be used in the payment requests as a value of ‘merchantId’ parameter, and the Secret Key used to sign the payment request.

### Use Case Workflow
1. The customer on the Partner’s website chooses the goods or services, confirms the order and as a payment method chooses the Wishround Checkout Option.
2. The Partner forms a request with parameters of the order (the description of a payment form is below) and sends the request to the URL of the Wishround payment service.
3. From the Partner’s website the Customer follows the URL of the Wishround payment service.
4. The pay.wishround.com service performs user authorization, displays user’s account and wallet details, and suggests paying for goods using Wishround. In case of an insufficient amount, to perform the payment for the goods, the user gets a respective message and a further script is not fulfilled.
5. The user confirms the payment by clicking the “Pay” button.
6. As a result of a successful order payment, the web money is credited to the Partner’s wallet in the [Mangopay](http://mangopay.com) system and the Wishround system forms and sends a notification about the successful order payment to the Partner’s URL, which was listed in the respective parameter of a payment form.
7. In the case of an unsuccessful payment the system sends the code and an error description to the Partner’s URL for errors, which was listed in the respective parameter of a payment form. 
8. The Customer can return to the Partner’s website after completing the order payment.

### Payment Form Parameters Description

The Payment Form contains information about the order, about the partner and other additional information.
The payments form must be sent to the URLs:  

Country | Production Env. | Sandbox Env.
------------ | ------------- | -------------
Ukraine | `https://pay.wishround.com/ua/InitCheckout` | `https://sbox1wishround20pay.azurewebsites.net/ua/InitCheckout`
Poland | `https://pay.wishround.com/pl/InitCheckout` | `https://sbox1wishround20pay.azurewebsites.net/pl/InitCheckout`
:uk: United Kingdom | `https://pay.wishround.com/uk/InitCheckout` | `https://sbox1wishround20pay.azurewebsites.net/uk/InitCheckout`


These forms must be sent in UTF-8 encoding. To do this, you need to add the following parameter to the form:
`<form accept-charset="UTF-8">…</form>`

### List of Checkout API parameters
Fields Set | Required | TYPE  | Description
------------ | ------------- | ------------- | -------------
**merchantId** | :white_check_mark: | GUID | Unique identifier of a partner, it is provided upon registration
**amount** | :white_check_mark: | float | Amount of payment
**currency** | :white_check_mark: | string(3) | Currency of payment represented in the form of a three-symbol code ISO 4217 (currently UAH, EUR, USD, GBP is supported)
**orderId** | :white_check_mark: | string(50) | Identifier of the order on the partner website (it must be unique)
**description** | - |  string(500) | Description of the order
**tag** | - |  string(500) | Additional information, can be used by partner to associate the payment
**formType** | :white_check_mark: | ["popup", "window"] | A type of the form, available values are popup or window (currently only the ‘popup’ type is supported)
**successUrl** | - | string(200) | Partner URL, where user will be redirected in case of successful payment
**errorUrl** | - | string(200) | Partner URL, where user will be redirected in case of unsuccessful payment trial
**shopUrl**  | - | string(200) | Only for payment aggregators - a shop URL, from which a payment is actually made
**hash** | :white_check_mark: | string(128) | Payment request signature. Please see below the signature forming algorithm





### Payment Request Signature Forming Algorithm
1. Sort all the parameters passed in the request in alphabetical order.
2. For each parameter form pairs of ‘key=value’ and concatenate them into one string.
3. Concatenate the resulting string with a secret key (secretKey), provided upon registration of a partner.
4. For the string obtained in the third step, calculate a hash with a sha512 algorithm. The resulting string is used as the payment request signature.
5. ** The fields with the ‘null’ value must NOT be used when forming the signature! **

### Example of the Payment Form
```html
<form accept-charset="UTF-8" action="https://pay.wishround.com/pl" method="post">
	<input type="hidden" name="merchantId " value="6c970b1a-dcc4-411a-ad69-989301d149fb" />
	<input type="hidden" name="amount" value="399.99" />
	<input type="hidden" name="currency " value="UAH" />
	<input type="hidden" name="orderId " value="cf7e14e8e3d25a7ab" />
	<input type="hidden" name="description" value="Jack Daniel's Tennessee Honey 0.7L 35%" />
	<input type="hidden" name="formType " value="popup" />
	<input type="hidden" name="successUrl " value="http://myshop.com/redirecturl" />
	<input type="hidden" name="errorUrl " value="http://myshop.com/payerror" />
	<input type="hidden" name="hash" value="83af7d9c98ed2dc1e5b3f027f25e4f40525474291230146362c7585244d840d5b7f8fb0775d050543d134aae8877bf4a3923c93958cb49631c83356d27165676" />
	<input type="submit" value="Pay" />
</form>
```
### IMPORTANT Remarks :heavy_exclamation_mark:
1. The dot (.) delimiter must be used as a decimal delimiter in the payment amount. 
2. For the **successUrl** and **errorUrl** values the general parameter success with a numeric value of 1 or 0 will be added, this is necessary to indicate the success/failure of payment respectively.  The value of this parameter must be taken into account if ‘successUrl’ and ‘errorUrl’ are sent to the same URL address.
3. For the **successUrl** and **errorUrl** values the general parameter checkoutid will be added with a string value (string[50]),  indicating the number of payment in the Wishround service. Please note, that in case of some errors this option may not be available.
4. For the **errorUrl** value, the parameter **errnum** will be added, containing an error code (error codes are described below)

### Error Codes (FORM)
Code | Description
------------ | -------------
0 | No errors
1 | System error
2 | Partner identifier is not specified (merchantId)
3 | Wrong partner identifier (merchantId)
4 | Internal error during checking a partner identifier (merchantId)
5 | Unregistered partner identifier (merchantId)
6 | Payment amount is not specified (amount)
7 | Insufficient amount (amount)
8 | Amount is in the wrong format (amount)
9 | Payment currency is not specified (currency)
10 | Invalid currency (currency)
11 | Order number is not specified (orderId)
12 | Form type is not specified (formType)
13 | Invalid form type (formType)
14 | Parameter ‘successUrl’ is not a correct URL address
15 | Parameter ‘errorUrl’ is not a correct URL address
16 | Request from an invalid IP address 
17 | Accepting payments for this partner is disabled
18 | Request signature hash is not specified (hash)
19 | Invalid request signature hash (hash)
20 | Internal server error
21 | Wrong payment number (checkoutId)
22 | Payment number is not specified (checkoutId)
23 | Parameter ‘shopUrl’ is not a correct URL address
24 | Payment has been cancelled by the user

# API Methods
### The Payment Status Check
POST `https://pay.wishround.com/ua/api/1.0/GetCheckout`

####Request Parameters

Fields Set | Required | TYPE  | Description
------------ | ------------- | ------------- | -------------
merchantId | :white_check_mark: | GUID | partner identifier
orderId | - | string(50) | identifier of an order on the partner website
checkoutId | - | string(50) | identifier of a payment in the Wishround service
hash | :white_check_mark: | string(128) | request signature, formed according to the algorithm described above

One of the parameters **orderId** or **checkoutId** is obligatory to be present as it is used for the payment search

####Response Parameters

Fields Set | TYPE  | Description
------------ | ------------- | -------------
merchantId | GUID | Unique partner identifier, it is issued at the registration
checkoutId | GUID | Payment identifier in the Wishround service
orderId | string(50) | Order identifier on the partner website
amount | float | Payment amount
currency | string(3) | Payment currency represented in the form of a three-symbol code
description | string(500) | Order description
statusId | string(20) | Payment status (created, processing, success, fail)
successUrl | string(200) | Partner URL, where user will be redirected in case of successful payment
errorUrl | string(200) | Partner URL, where user will be redirected in case of unsuccessful payment trial
shopUrl | string(200) | Only for payment aggregators - a shop URL, from which a payment is actually made
hash | string(128) | Payment request signature, formed by the algorithm described above

####The Request Sample in JSON Format
```json
{
  "merchantId": "6d3bf1c5-810a-4c4b-a7c1-051ca85011f5",
  "orderId": "cf7e14e8e3d25a7ab",
  "hash": "9ed0e02e1e8439f2babb9697cf7e14e8e3d25a7abce66018adf299ec667068f57c076c4669ee884b7bda9bcde45aeb59f2c0777f3d09e9a6e766b00fdbc66c11"
}
```

####The Response Sample in JSON Format
```json
{
  "merchantId": "6d3bf1c5-810a-4c4b-a7c1-051ca85011f5",
  "checkoutId": "bcf4328f-90a4-4f03-b703-aed4bfe3ebe1",
  "orderId": "cf7e14e8e3d25a7ab",
  "amount": 399.0,
  "currency": "UAH",
  "description": "Jack Daniel's Tennessee Honey 0.7L 35%",
  "statusId": "created",
  "successUrl": "http://myshop.com/redirecturl",
  "errorUrl": "http://myshop.com/payerror",
  "shopUrl": null,
  "hash": "57b8f7d9c98ed2dc1e5b3f027f25e4f40525474291230146362c7585244d840d5b7f8fb0775d050543d134aae8877bf4a3923c93958cb49631c83356d271b13d"
}
```

####The Response in Case of Error Sample in JSON Format 
```json
{
   "errors": {
      "code": 1,
      "error": " Invalid Signature"
   }
}
```

####Error codes (API)
Code | Error Description
------------ | -------------
0 | No errors
1 | Invalid signature hash
2 | Invalid request length
3 | Empty request 
4 | Invalid request format
5 | Invalid partner identifier (merchantId)
6 | Invalid request parameter
7 | Internal error
8 | Access to this method is denied for this partner
9 | Payment is not found in the Wishround service
10 | Insufficient amount on the account of the payer
11 | Payer is not found in the Wishround service
12 | Security system error

####Debugging
For debugging integrations, it is necessary to use a "sandbox."  
Description and links: [sandbox](https://github.com/wishround/checkout/wiki/Песочница-для-партнёров)

####Changes history
Date | The changes
------------ | -------------
29.01.2016 | The final version of the document
09.02.2016 | Added Error Code (FORM) #24