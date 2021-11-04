## Create an application

This page will guide you through the process of creating an application instance with your Architected account

> In section we will create an application appliance that will give you an API endpoint and credentials to start coding against. The current API capabilities in this prototype deliver identity management which we will see in action in the upcoming section.

[1] Navigate to <a href="https://mgmt-web-au-alpha.diztribute.com/signin" target="_blank">https://mgmt-web-au-alpha.diztribute.com/signin</a>, enter your credentials and submit the form.

<img src="documentation/images/2_image001.png" width="800">

[2] Enter the verification code 135791 and click ‘Verify’

<img src="documentation/images/2_image003.png" width="800">

You have now signed in and can view your organisation dashboard. As this is a new account there will be no usage stats / activity or applications. In the next step we will proceed to create your first application.

<img src="documentation/images/2_image005.png" width="800">

[4] Create your first application

4.1 Click on the ‘New Application’ button or the ‘Create your first application’ link to launch the create application modal

4.2 Enter an application name and then choose the region where you would like your application to be hosted.

Note your api endpoint and customer data will all be located in this region so choose based on data
residency and latency requirements.

<img src="documentation/images/2_image007.png" width="800">

Click ‘Next’ to review

<img src="documentation/images/2_image009.png" width="800">

Click ‘Create’ once ready.

_Appliance setup may take between 20-30 seconds to complete so please be patient_ 😊

4.3 Review you application

After setup is complete you will be taken to the details page where you will be provided with you application key and endpoint URL for your API requests.

<img src="documentation/images/2_image011.png" width="800">

The Settings tab allows for customisation of the IAM experience / Token Behaviour / Email templates available in your client applications that you build against the API.

_Note: Not all features are currently active._

<img src="documentation/images/2_image013.png" width="800">

The Access Tokens tab provides the credentials for your client applications to authenticate against the API

<img src="documentation/images/2_image015.png" width="800">

At this stage we are ready to move on to the next step and download the sample code for your first Blazor client app
