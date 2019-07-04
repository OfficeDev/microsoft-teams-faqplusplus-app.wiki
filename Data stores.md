The app uses the following data stores:

1. Azure Storage Account
   * [Table] Storage for bot related configurations (welcome message, KbId, and TeamId)
   * [Table] For having the status values of a request
   * [Table] For tracking the requests that are sent by a user
   * [Table] For tracking the requests that are incoming to the SME team.
2. Azure Search service list item index, created and maintained by the QnAMaker cognitive service.

All these resources are created in your Azure subscription. None are hosted directly by Microsoft.

# Storage account
## BotConfig Table
The **BotConfig** table stores data about the necessary configurations that are required for the bot.