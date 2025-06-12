---
title: Outlook 365
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
## Setting up Outlook 365 in CRM

> 📘
>
> Inspiretec will setup the CRM to be accessible on these IP ranges [https://docs.microsoft.com/en-us/office365/enterprise/urls-and-ip-address-ranges](https://docs.microsoft.com/en-us/office365/enterprise/urls-and-ip-address-ranges)

> 📘
>
> Inspiretec will need to setup Outlook in [Super Admin](doc:super-admin)

To setup Outlook 365, go to Integrations and setup your credentials.

Once set up each time a user logs in, it will ask them to link their credentials if they are not linked currently.

To link your account click the Outlook link which will take you an Office 365 page, you will log in here with your Microsoft credentials.

## Setting up Outlook 365 in Outlook

Use this guide to set up an application in Office. Once set up Inspiretec will need the application "id" and "secret" to configure our side.

[https://docs.microsoft.com/en-us/office/office-365-management-api/get-started-with-office-365-management-apis](https://docs.microsoft.com/en-us/office/office-365-management-api/get-started-with-office-365-management-apis) 

**Further Details:\
Setting up Office 365 Integration to CRM**

1. Go to your Microsoft Entra Admin Centre
2. Navigate to Applications>App Registration on the Menu positioned to the left. 

![](https://files.readme.io/d1812ea-Entra_App_registration.png "Entra App registration.png")

3. Select New Registration
4. Enter a name like CRM UAT Inspiretec (initial integration should be tested on the UAT)

**Supported Account Types**

5. Select Supported Account Type: *Accounts in any organizational directory (Any Azure AD directory - Multitenant)*

**Redirect URI**

6. Select: *Web* from the platform list
7. Enter the URL with /office365/auth \*\*\* Find example 
8. Press Register 

![](https://files.readme.io/4ba42d0-UAT_outlook.png "UAT outlook.png")

**App Registrations**

9. Copy the *Application (client) ID* to your clipboard **(you will need to provide this to Inspiretec once you have finished the outlook setup)**
10. Under *Client credentials* press *Add a certificate or secret*

![](https://files.readme.io/1a977c9-app_reg.png "app reg.png")

**Certificates & secrets**

11. Add a *New client secret*
12. In the description title it appropriately (example: CRM UAT Inspiretec)
13. Choose the expiration time of your secret from the drop down and *Add* the secret. 
14. Copy the *Value* to your clipboard **(you will need to provide this to Inspiretec once you have finished the outlook setup)**
15. Copy the *Secret ID* to your clipboard **(you will need to provide this to Inspiretec once you have finished the outlook setup)** 

![](https://files.readme.io/ddad7f0-value_secret_id_.png "value secret id .png")

**Authentication**

16. Navigate to the Authentication area under the manage page menu

![](https://files.readme.io/33bca7b-sub_menu.png "sub menu.png")

17. Scroll down to the *Implicit grant and hybrid flows* area and select both tokens.

![](https://files.readme.io/c3c069e-tokens.png "tokens.png")

18. Scroll down to the *Supported account types* area and select the relevant account type

![](https://files.readme.io/355d8d7-supported_accounts.png "supported accounts.png")

19. Save, contact Inspiretec support and provide them with the:

* Application (client) ID
* Value
* Secret ID

**CRM** 

20. Log in to CRM with the correct permissions
21. Navigate to Settings>Integrations>Outlook/Office 365>Configure>Sign in  
22. On pressing sign in you should be taken to a permissions request, give consent via the node and Accept.  

![](https://files.readme.io/4c51bd4-permissin_page_.png "permissin page .png")

23. Once the process is completed you will be taken back to CRM and it should view as below. 

![](https://files.readme.io/dadc0d8-final_.png "final .png")

## What does the Integration do?

If a client/agent which exists in the system (with their email set in client details) emails a user, which has linked their Microsoft account to their CRM account, then the email will be logged as an event on the client profile.

If a user, which has linked their Microsoft account to their CRM account, emails a client/agent which exists in the system (with their email set in client details), then the email will be logged as an event on the client profile.

The events include:

* Subject
* Direction
* Date/time 
* Body of email (only if approved during set up for security reasons)
* Flag to confirm if the email has an attachment

> ❗️
>
> This will log **ALL** emails which fall into the above criteria.
>
> This means that if [jim@travel.co.uk](mailto:jim@travel.co.uk) is a CRM user, and puts his email as the client's email. All emails Jim receives will be logged. If you don't wish for this to happen then you will need to blacklist @travel.co.uk domain.
