- [Mollie Account](#1-mollie-account)
- [Install Module](#2-install-module)
- [Finalizing Steps](#3-finalizing-steps)

## 1. Mollie Account
First, you need your own Mollie Account. If you don't have an account already, please go to [Mollie signup page](https://www.mollie.com/signup/) and create a new account.

## 2. Install Module

**Step 1:** Please click on the `System` tab on the OROCommerce® dashboard.

**Step 2:** In the menu list, click on the `Manage Integrations` tab.

**Step 3:** To create new Mollie integration, click on the `Create Integration` button.

**Step 4:** From the list of installed integrations, please choose the Mollie integration type and fill in all necessary data. The access token can be generated on the Mollie dashboard under the `Developers` » `Organization Access Tokens` tab and you must allow the following permissions: 

* Customers Read
* Customers Write
* Invoices Read
* Onboarding Read
* Onboarding Write
* Orders Read
* Orders Write
* Organizations Read
* Organizations Write
* Payments Read
* Payments Write
* Profiles Read
* Profiles Write
* Refunds Read
* Refunds Write
* Settlements Read
* Shipments Read
* Shipments Write
* Subscriptions Read
* Subscriptions Write

By clicking on the `Verify token` button, access token and permissions will be validated.

**Step 5:** If a token is correct, a proper message will be shown. Please click on the `Save and New` button.

**Step 6:** Created integration will be listed along with the other created integrations.

**Step 7:** To manage the integration, please click on the specific Mollie integration in the data grid. Integration dashboard will be displayed.

## 3. Finalizing Steps

Under the `Authorization` tab, the organization API token and mode can be changed.

![mollie-configuration](https://user-images.githubusercontent.com/6854736/109178788-84f7f680-7789-11eb-9ecf-cb10f936278f.png)

Under the `Website profile` tab, the Mollie website profile can be selected.

![mollie-website-profile](https://user-images.githubusercontent.com/6854736/109178941-ae188700-7789-11eb-8d69-397fc58116c8.png)


