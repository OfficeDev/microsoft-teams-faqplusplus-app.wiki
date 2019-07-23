The app uses the following data stores:

1. Azure Storage Account
   * [Table] Storage for bot related configurations (welcome message, KbId, TeamId, and static tab text)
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
StaticTabText | The static tab text, would be the standard text that is displayed in the help tab which will be installed along with the bot in a personal scope. The static tab text will be configured by the configurator application, and is publically accessible with no authentication.
WelcomeMessage | The welcome message is a configurable text that the bot would send to the user the very first time that a user installs the bot in a personal scope.

## TicketInfo Table
The **TicketInfo** table stores data about tickets (or requests) that are posted to the SME Team by the bot on behalf of a user. The following attributes are stored:

|Attribute | Comment|
-----------|---------
AssignedTo | The SME user that is assigned a ticket. Note, in the context of FAQ++ app template, once the status of a ticket is updated by a SME user, the ticket will be assigned to the same SME user.
CardActivityId | The activity id which will uniquely identify the ticket.
DateAssigned | The date and time when the SME user has assigned the ticket to themselves.
DateCreated | The date and time when the ticket was posted by the FAQ++ Bot to the SME Team on behalf of the user.
OpenedBy | The alias of the SME user that has updated the status of the ticket.
OpenedByConverationId | The id of the conversation in the SME Team general channel in which the ticket was posted.
Status | The status of the ticket - which is represented by an integer value. 0 represents Open; 1 represents Assigned; and 2 represents Closed.
Text | Having the necessary comments (if applicable)
ThreadConversationId | The thread id to which the replies can be posted.