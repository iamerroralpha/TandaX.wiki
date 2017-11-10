As you may know, I am convinced that developing a payment system is vital for the company, not only to TandaX, but for the long term group Tra....; Therefor I have been doing some research about how to develop a new payment system, that will help to the more abitious projects.

The faster we develop this payment system, the faster we will be enjoying the benefits of it; it will be painful, and it will be an expensive and risky investment, but it is worth the try.

I am keeping all the informatin of my research here:

**[Architecture of the payment sistems](https://www.ecommercewiki.org/Slide:20150806_-_Payment_Systems_Architecture):**

1. The merchant's website sends a CC transaction to "Payment Gateway" via a secure site connection.

2. The "Payment Gateway" receives the credit card transaction request and submits it using a secure site connection to the "Merchant Bank’s Processor".

3. The "Merchant Bank’s Processor" sends the complete transaction request to the "CC Network" (financial system network that is used to process CC transactions).

4. The "CC Network" forwards the complete transaction to the "Customer’s CC Issuing Bank".

5. The "Customer’s CC Issuing Bank" accepts or refuses the transaction depending on the customer’s available funds and sends back the results to the "CC Network".

6. Then the "CC Network" transmits the results to the "Merchant Bank’s Processor".

7. The "Merchant Bank’s Processor" sends the results to the "Payment Gateway".

8. The "Payment Gateway" saves the results of the transaction and then transmits those results to the merchant’s website who deliver them to the end customer. This is the end of the approval process, which usually takes less than 3 seconds.

9. If the The "Customer’s CC Issuing Bank" has approved the transaction, it will send the funds to the "CC Network".

10. The "CC Network" sends the funds to the Merchant’s Bank. Within two to four business days the "Merchant’s Bank" will deposit the funds in the Merchant's bank account. That is called the settlement process. 


**[Mastercard](https://developer.mastercard.com/apis) and [VISA](https://developer.visa.com/) have their own apis:**

Nevertheless, the use of their platform is directed **to credit and debit cards**, not exactly to an **account** that allows you to transfer money from a consumer's account to the company's one

Also, this APIs are made to connecton with the main services of these two providers, that **charge a percentual ammount of each transaction**.