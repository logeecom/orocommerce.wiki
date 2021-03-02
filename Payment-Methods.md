- [What Payment Methods are available?](#what-payment-methods-are-available)
- [Set up a Payment Method](#set-up-a-payment-method)

## What Payment Methods are available?
The integration will create payment methods for all methods that are allowed and enabled in your Mollie account.

This means you need to assign the correct "Organization API Token" and an "Environment" setting in the integration before importing payment methods.

If a payment method is somehow not created, it might have to do with either invalid credentials or that
not all required payment methods are unlocked in Mollie.

## Set up a Payment Method

**Step 1:** Please click on the `System` » `Payment Rules` and then click on the `Create Payment Rule` button.

**Step 2:** Please fill in all the necessary data.  In the payment rule configuration, you can configure:

* Payment currency
* Destinations (country, state, and postal codes) to apply the specific payment rule for.
* Expression that describes the conditions when this payment rule is used. For detailed information about the expression language used in the shipping and payment rules, please see the [Expression Language for Payment Rules guide](https://doc.oroinc.com/user/back-office/system/shipping-rules/expression-lang/#payment-shipping-expression-lang).
* Website(s) that the payment rule should apply to. Please note that the application of payment rules to websites is only available for Enterprise customers.
* Payment rule applied when the billing address matches the provided destination(s) during the customer checkout process.

![image2019-8-19_11-35-4](https://user-images.githubusercontent.com/6854736/109285003-d0111880-7820-11eb-8d94-c8025d47e32f.png)

In the `Payment Method Configuration` section, you can select from the `Method` drop-down all active Mollie payment methods (along with the default OroCommerce payment methods).

![image2019-8-19_13-0-16](https://user-images.githubusercontent.com/6854736/109285148-fe8ef380-7820-11eb-8fcf-14e4d5c1dd47.png)

**Step 3:** The created rule will be listed with the other payment rules.

![mollie-fill-payment-method-view](https://user-images.githubusercontent.com/6854736/109283815-7d832c80-781f-11eb-8850-733368c1a55d.png)

OROCommerce® Payment Configuration
https://doc.oroinc.com/user/concept-guides/payment-configuration/#user-guide-payment

OROCommerce® Expression Language for Shipping and Payment Rules:
https://doc.oroinc.com/user/back-office/system/shipping-rules/expression-lang/#payment-shipping-expression-lang

