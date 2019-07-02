# Solution overview
The **FAQ++** app template has the following main components:
1. FAQ++ Bot: A web app that would serve as the UI/UX for the end user, and the SMEs (**S**ubject **M**atter **E**xperts)
2. Configuration app: A web app that lets app administrators manage the various settings required for the app. Some of the settings include, but are not limited to: the KbID (referring to the QnAMaker Knowledge Base); the TeamID which the bot can send messages; and others.
3. QnAMaker: The Azure resource which acts as the repository for all the materials to populate a Knowledge base.

# QnAMaker
FAQ++ uses the QnAMaker to index the knowledge base data and responds to user queries. QnAMaker takes care of stemming and matching close variants.

For more details about QnAMaker, please refer to the [QnAMaker Documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/qnamaker/overview/overview).

# FAQ++ Bot
The FAQ++ Bot is built using [Bot Framework SDK v4 for .NET](https://docs.microsoft.com/en-us/azure/bot-service/dotnet/bot-builder-dotnet-sdk-quickstart?view=azure-bot-service-4.0) and [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.2).

The app implements a conversation to interact with the end user to query the knowledge base. In the case that a user receives an answer from the knowledge base which is not satisfactory, the app will provision the opportunity to ask experts through a command menu.