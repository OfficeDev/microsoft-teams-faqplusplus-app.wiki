# Solution overview
The **FAQ++** app template has the following main components:

1. **QnAMaker**: A set of resources that comprise the QnAMaker service that queries the knolwedge base and returns results. Data is fed to QnAMaker knowledge bases in the form of question and answer pairs through which answers are returned to the user's bot queries.
2. **Web App Bot**: A personal bot that can be installed in both teams and personal scope. Users in personal scope can: ask a question to the bot which queries the QnAMaker knowledge bases; share feedback about the response or share feedback about the application; and ask for assistance from subject matter experts.
3. **Messaging Extension**: An Azure App Service web app that implements the following functionality:
   - Messaging extension
   - Task module for the search interface
   - Logic to search user inquiry and all associated data.
4. **Configuration Application**: An Azure Web App Service that allows administrators to configure the FAQ Bot to be added for any team.

## QnAMaker
The FAQ bot uses QnAMaker to query the knowledge base which has question and pairs that are used to respond to queries. QnAMaker takes care of stemming and matching close variants. The responses returned by QnAMaker are based on a score threshold. 

For more details about QnAMaker, please refer to the [QnAMaker Documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/qnamaker/overview/overview)

## Web App Bot
The FAQ Bot is built using [Bot Framework SDK v4 for .NET](https://docs.microsoft.com/en-us/azure/bot-service/?view=azure-bot-service-4.0), and [ASP.NET Core 2.2](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.2). The bot can be installed in both team scope and personal scope. There is a two-way communication between the personal and team scope. The bot installed in the personal scope can post user requests to the bot that has been installed in the team scope. Any updates that are made by the bot in the team scope would be communicated to the bot installed in personal scope. All interactions between the bot and the user are shown in adaptive cards.

For more details about adaptive cards, please refer to the [Adaptive Cards documentation](https://docs.microsoft.com/en-us/adaptive-cards/).

### Bot in personal scope
The following features are available when the bot has been successfully installed in a personal scope:
