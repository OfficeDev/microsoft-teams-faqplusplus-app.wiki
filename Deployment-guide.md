# Prerequisites
To begin, you will need: 
* An Azure subscription where you can create the following kinds of resources:  
  * An app service
  * An app service plan
  * Bot channels registration
  * Azure storage account
  * Azure search
  * QnAMaker cognitive service
  * Application Insights
  * Valid UPN's list of the individuals who will need access to configuration web app.
* A copy of the FAQ++ app GitHub repo (https://github.com/OfficeDev/microsoft-teams-faqplusplus-app)

# Step 1: Register FAQ++ Microsoft Azure AD application
Register two Azure AD applications in your tenant's directory: one for the FAQ++ Bot, and another for the configuration app. Prior to having any apps registered, ensure to have a resource group properly created.

1. Log in to the Azure Portal for your subscription, and go to the "App registrations" blade [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredAppsPreview).
2. Click on "New registration" and create an Azure AD application.
   1. **Name**: The name of your configuration application (i.e. "Configuration App")
   2. **Supported account types**: Select "Account in this organizational directory only"
   
   ![image1](Images/azure-config-app-step1.png)

   3. Copy the **Client ID** and **Tenant ID** values which will be used in the deployment. It is recommended that you copy these values into a text file, using an application like Notepad. The ClientID is the application ID of the configuration web app. The TenantID is the tenant ID of your Azure subscription.
   
   ![image2](Images/azure-config-app-step3.png)

   4. Ensure that the for the Configuration Web App, the id_tokens authorization is enabled. To do so, after you have registered the configuration web app through app registrations, navigate to the tab that reads "Authentication" and in the middle pane scroll down to the point where the text reads "To enable the implicit grant flow, select the tokens you would like to be issued by the authorization endpoint:". Click on the check box that reads "ID tokens".

    ![image3](Images/azure-config-app-step4.png)

# Step 2: Deploy to your Azure subscription

# Step 3: Finish setting up the configuration app

# Step 4: Create the Teams app packages
For the FAQ++ App Template, we recommend creating two Teams app packages because the FAQ++ Bot is being used in both a personal scope and team scope. Therefore, there should be one Teams app package that contains the bot only. Another Teams app package would contain the messaging extension and bot - and that Teams app package would be sideloaded into the SME team.