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
|RowKey|The RowKey is a random generated GUID which also represents the TicketId.
|Timestamp|The date and time at which the ticket was created.
|CardActivityId|This is the activityId which represents the activity of when a ticket has been created.
|DateAssigned|The date which a ticket has been assigned to a SME.
|DateCreated|The date which a new ticket has been created.
|OpenedBy|The end user that has opened the newly created ticket.
|OpenedByConversationId|The 1:1 conversation btween the bot and the user in which the ticket was created and posted to the SME team.
|Status|The status of the ticket which could represent either of 3: 0 for Closed; 1 for Open; or 2 for Assigned.
|Text|The user provided text for the description.
|TicketId|This is a random GUID which will be pivotal in updating the ticket status.
|AssignedTo|The SME user that a ticket is assigned to.
|AssignedToObjectId|The AAD Object ID of the SME user that has self-assigned a ticket.
|ThreadConversationId|The conversationId in the context of the SME team General channel.
|KbEntryQuestion|The exact question that is stored in the knowledge base.
|KbEntryResponse|The response that is tied to the question in the knowledge base.
|OpenedByFirstName|The first name of the user who opened a ticket.
|OpenedByObjectId|The AAD Object ID of the user that opened a ticket.
|OpenedByUpn|The email address of the person who opened a ticket
|EndUserTitle|The title of the end user request