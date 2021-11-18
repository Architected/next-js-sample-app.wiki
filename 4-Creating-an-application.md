> This page will guide you through the process of creating an application instance with your Architected account.
>
> After completing this section you will have an API endpoint and credentials that will enable to integrate with the Architected services.

[1] Sign in to your account so that you are on the account dashboard screen

<img src="https://dzappstordevmgmtauest.blob.core.windows.net/assets/documentation/3_image001.png" width="800">

[2] Click on the ‘New Application’ button or the ‘Create your first application’ link to start

2.1 Enter an application name and then choose the region where you would like your application to be hosted.

_Note your API endpoint and customer data will be located in this region so choose based on data residency and latency requirements._

<img src="https://dzappstordevmgmtauest.blob.core.windows.net/assets/documentation/3_image002.png" width="800">

2.2 Click ‘Next’ to review

<img src="https://dzappstordevmgmtauest.blob.core.windows.net/assets/documentation/3_image003.png" width="800">

2.3 Once ready click ‘Create’.

Setup may take between 20-30 seconds to complete so please be patient.

[3] Review you application

After setup is complete you will be taken to the application details page. The default tab, 'Details', provides you with your application key and endpoint URL.

<img src="https://dzappstordevmgmtauest.blob.core.windows.net/assets/documentation/3_image004.png" width="800">

The 'Settings' tab allows for customisation of IAM, token and messaging settings.

<img src="https://dzappstordevmgmtauest.blob.core.windows.net/assets/documentation/3_image005.png" width="800">

The 'Access Tokens' tab provides credentials for client API requests

<img src="https://dzappstordevmgmtauest.blob.core.windows.net/assets/documentation/3_image006.png" width="800">

_Note applications have two environments available for use in trial mode, Settings and Access Tokens are isolated accross *dev* and *uat* there data and changes can be made in one without affecting the other. The current environment can be changed using the select box in the top right hand side of the screen._

Once you have created your first application you can now proceed to configure one of the sample apps to test calling your back end api.

Choose from one of the below samples to continue:

- [nextjs sample app](https://github.com/Architected/next-js-sample-app/blob/main/app.md)
- React Native sample application (guide coming soon)
- Blazor sample application (guide coming soon)
