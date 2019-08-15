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
1. Welcome message and tour: As soon as the bot is installed in a personal scope, the user will receive a welcome message along with the "Take a tour" action button. When the user clicks this button, the bot will reply rendering a carousel of UI cards providing information on how this bot works in the personal scope.
2. Bot menu - an inverted dropdown list of 3 commands, which enables the user to interact with the bot in a more convenient manner. The following list below contains the available bot menu commands:  
   * Ask an expert - user can directly interact through bot to a team to which the bot is added to.
   * Share feedback - user can share feedback and provide a rating on overall bot app performance to the team
   * Take a tour - users are provided a carousel of UI cards which helps them to understand how the bot works in personal scope.
3. Querying QnAMaker Knowledgebases
This feature helps the user to ask a question to the bot, and the bot would query a pre-configured knowledge base and responds to the user from the available question and answer pairs and threshold settings. The following are the features are available to the user when a question is asked to the bot.  

A response UI card is shown to the user which will have the answer to the user question and is available with two action submit buttons.  
* **Ask an expert** - submit action will render a UI card through which users can submit a question to the team if they need any additional support for their question. A ticket is created for the user question and a notification is sent to the channel where the team members are notified about the latest ticket details. Users will get timely updates on the status of their ticket (i.e. if the ticket is assigned, or closed). Users are always provided with an option to ask an expert again if their request has been closed.
* **Share feedback** - submit action will render a UI card with a dropdown on feedback rating through which users can provide thier rating on the results from QnAMaker knowledge base and can optionally give a detailed description for the selected rating.
* When there is no match found to the user question in the QnAMaker knowledge base, the user is provided with a UI card where they can directly post a question to the team.

### Bot in Team Scope:
The following features are available when the bot is installed in team scope:
1. Welcome message and tour: As soon as the bot is installed in team scope, the team will receive a welcome message along with an action that reads "Team tour". When a member of the team clicks on that button, the bot will render a carousel of UI cards providing the information on how this bot works in the team scope.
2. Team members can install the bot in personal scope and ask questions, but not by at-mentioning the bot in the team. When a team member at-mentions the bot in the team that the bot has been installed - it would be considered as an unrecognized input for the team scope. The bot responds by providing a message, and the action that reads "Team tour".
3. The FAQ bot in the team scope will post notifications whenever additional expert help is required or whenever the end user has feedback to provide regarding answers that the bot retrieved from the QnAMaker knowledge base or has feedback about the application in general.
4. Team members can directly engage the end users in a 1:1 chat to collect more information about the enquiries.
5. Team members are able to self-assign queries, and updates are posted to the General channel with details which include but are not limited to: the team member handling the inquiry, the status of an inquiry

## Messaging Extension
The messaging extension is built using the [Bot Framework SDK v4 for .NET](https://docs.microsoft.com/en-us/azure/bot-service/?view=azure-bot-service-4.0), [ASP.NET MVC 5](https://docs.microsoft.com/en-us/aspnet/mvc/mvc5), and [ASP.NET Web API 2](https://docs.microsoft.com/en-us/aspnet/web-api/index).  
The app implements an [action-based command](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/messaging-extensions/create-extensions?tabs=typescript) to launch the search experience in a [task module](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/task-modules/task-modules-overview). The task module is an embedded page in which the user selects the list to search, then searches the list by entering a query string. The page sends the query string to a search endpoint on the app and then displays the current set of results. When the user has picked an item to share, the page [completes the messaging extension flow](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/messaging-extensions/create-extensions?tabs=typescript#compose-extension-result-response) by dropping a result card into the compose box.  
The app exposes an endpoint that triggers a refresh of the knowledge bases, at the interval specified when the list was originally configured. A logic app pings this endpoint every 6 hours but note that we don't refreshe the knowledge base until after the configured refresh interval for the list has elapsed.

## Configuration App
The configuration app is a standard [ASP.NET MVC 5](https://docs.microsoft.com/en-us/aspnet/mvc/mvc5) web app. The configuration app will not be used frequently, so the included ARM template puts it in the same App Service Plan as the messaging extension and the QnAMaker search.  
The configuration app offers Create/Read/Update/Delete (CRUD) operations on the set of stickers. When the admin is satisfied with the set of stickers to return, they update the stickers configuration file used by the messaging extension by pressing a button in the web app.