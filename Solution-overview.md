# Solution overview
The **FAQ++** app template has the following main components:
1. **FAQ++ Bot**: A web app that would serve as the UI/UX for the end user, and the SMEs (**S**ubject **M**atter **E**xperts)
2. **Configuration app**: A web app that lets app administrators manage the various settings required for the app. Some of the settings include, but are not limited to: the KbID (referring to the QnAMaker Knowledge Base); the TeamID which the bot can send messages; and others.
3. **QnAMaker**: The Azure resource which acts as the repository for all the materials to populate a Knowledge base.
4. **Messaging Extension**: The messaging extension will allow for SME Users to query incoming requests by date and by request status. 

# QnAMaker
FAQ++ uses the QnAMaker to index the knowledge base data and responds to user queries. QnAMaker takes care of stemming and matching close variants.

For more details about QnAMaker, please refer to the [QnAMaker Documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/qnamaker/overview/overview).

# FAQ++ Bot
The FAQ++ Bot is built using [Bot Framework SDK v4 for .NET](https://docs.microsoft.com/en-us/azure/bot-service/dotnet/bot-builder-dotnet-sdk-quickstart?view=azure-bot-service-4.0) and [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.2).

The app implements a conversation to interact with the end user to query the knowledge base. In the case that a user receives an answer from the knowledge base which is not satisfactory, the app will provision the opportunity to ask experts through a command menu.

## Bot Commands
The user can interact with the FAQ++ bot using the following commands:
1. Take a tour
2. Ask an expert
3. Share feedback

### Take a tour
When an end user clicks on the command that reads *Take a tour*, a message is posted to the bot. The bot would then return a carousel of cards delineating the functionality in the personal scope.

### Ask an expert
Whenever a user clicks on the command that reads *Ask an expert*, a message is posted to the bot. In response, the bot would post an adaptive card which contains a form. The form would let users input the following information: their first name, their company email address, and their question for the expert. At the bottom of the form would be a button that reads *Submit*.

When the *Submit* button is clicked, the following actions happen:
1. The end user would receive a notification from the bot saying that their request has been shared with the SME team.
2. A message will be posted to the General channel of the SME team which contains an adaptive card of the incoming request.

### Share feedback
The share feedback bot menu command would enable for the user to share feedback about the application as a whole. The details will not be tracked in the database. The execution flow is as follows:
1. The user invokes the share feedback command through the bot menu.
2. As a response, the bot will send the end user back a card where they are able to fill in the necessary details.
3. Once the end user clicks on submit, the following occurs:
 * The bot will notify the user that their feedback has been shared
 * The bot will also post a message to the team notifying the team that an end user has shared feedback - and a card would render in the General channel of the SME team.

# Messaging Extension
The Messaging Extension is built using the [Bot Framework SDK v4 for .NET](https://docs.microsoft.com/en-us/azure/bot-service/?view=azure-bot-service-4.0) and [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.2). The messaging extension would allow for SME users to be able to view tickets based on various criteria.