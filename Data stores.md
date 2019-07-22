The app uses the following data stores:

1. Azure Storage Account
   * [Table] Storage for bot related configurations (welcome message, KbId, and TeamId)
   * [Table] For tracking all of the requests and the necessary actions that impact a request - i.e. request is assigned to a SME
2. Azure Search service list item index, created and maintained by the QnAMaker cognitive service.

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

# Storage account

## ConfigurationInfo Table
The **ConfigurationInfo** table stores data about the necessary configurations that are required for the bot. The following attributes are stored:

|Attribute | Comment|
-----------|---------
KnowledgeBaseId       | This is the knowledge base Id for which the bot can return answers from the QnA Maker.
MSTeamId     | The team Id which the bot can be able to post messages whenever the end user asks for an expert's assistance with a query.
StaticTabText | The static tab text, would be the standard text that is displayed in the help tab which will be installed along with the bot in a personal scope.
WelcomeMessage | The welcome message is a configurable text that the bot would send to the user the very first time that a user installs the bot in a personal scope.