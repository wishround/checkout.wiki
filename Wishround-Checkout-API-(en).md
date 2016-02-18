### Connecting a Partner to the Service

This document explains how to connect a Partner to the Wishround Service. 
The service **pay.wishround.com** is used to receive payments for goods by means of amounts accumulated in the wallet at the **Wishround** service. To receive a payment, a partner must be registered in the system, obtain a unique ID and a secret key.
To register, please send the request to [support@wishround.com](mailto:support@wishround.com). The request will be reviewed and if approved, the response letter is sent to the Partner with a unique ID to be used in the payment requests as a value of ‘merchantId’ parameter, and the Secret Key used to sign the payment request.

### Use Case Workflow
1. The customer on the Partner’s website chooses the goods or services, confirms the order and as a payment method chooses the Wishround Checkout Option.
2. The Partner forms a request with parameters of the order (the description of a payment form is below) and sends the request to the URL of the Wishround payment service.
3. From the Partner’s website the Customer follows the URL of the Wishround payment service.
4. The pay.wishround.com service performs user authorization, displays user’s account and wallet details, and suggests paying for goods using Wishround. In case of an insufficient amount, to perform the payment for the goods, the user gets a respective message and a further script is not fulfilled.
5. The user confirms the payment by clicking the “Pay” button.
6. As a result of a successful order payment, the web money is credited to the Partner’s wallet in the [Mangopay](Mangopay.com) system and the Wishround system forms and sends a notification about the successful order payment to the Partner’s URL, which was listed in the respective parameter of a payment form.
7. In the case of an unsuccessful payment the system sends the code and an error description to the Partner’s URL for errors, which was listed in the respective parameter of a payment form. 
8. The Customer can return to the Partner’s website after completing the order payment.

