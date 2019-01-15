You can use the [SAP Conversational AI](https://cai.tool.sap) API to bring your bot to life !

Once you have created your bot on the [platform](https://cai.tool.sap) and built your conversation flow in the **Build** tab of your bot's page, you can use this SDK to make it interact with the world.

You can jump at the end of this page if you're looking for more detail on the **Conversation** returned by a call to the *converseText* method.

## Usage

Start by instantiating either a **Client** or a **Request** object, as shown below:

```java
Client client = new Client(YOUR_TOKEN);
Request request = client.request;
```


### Converse

You can then interact with it using the *converseText* method, as follows:

```java
Client client = new Client(YOUR_TOKEN);
Conversation conversation = client.textConverse(YOUR_TEXT);
```

You can also send a *.wav* file for your bot to understand, as shown below:

```java
Client client = new Client(YOUR_TOKEN);
Response response = client.fileRequest(YOUR_FILE);
```

#### Conversation Token

Each time you want to start a new conversation, just call *textConverse*. In the response, your Conversation object will have his own conversationToken.

```java
Conversation conversation = client.textConverse(YOUR_TEXT);
conversation.getConversationToken();
```


#### Action

In the response you get from calling *converseText*, you can access action objects as follows:

```java
Conversation conversation = request.converseText("What's the weather in Paris?")
conversation.getAction();
\\You can access to the action class attribute like this
conversation.getAction().getSlug()
conversation.getAction().getDone()
conversation.getAction().getReply()
```

An action is a wrapper around the intent detected, and contains, along with a slug and a reply, a boolean called *done* that you can use to check if the current action is complete or not (if there's a missing notion for example).

#### Memory management

Each conversation has an attribute - called 'memory' - used to store the notions extracted from the input it receives.
For example, if your user starts the conversation by telling his name, and you need it later in the conversation, you don't need to ask him again, it will be stored in the 'memory' object.

The Conversation class provides a lot more attributes and methods, such as methods to manage the memory inside your conversations, as documented at the end of this page.

### Connect

You can use the [Connect API]() of this SDK to connect your bot to channels like Messenger, Kik or Slack.

You can find more information [here]().

# Conversation

An instance of Conversation is generated after a call to the *textConverse* method.

### Attributes

An instance of the Conversation class provides each of the following attributes:

| Attributes        | Type                                                |
| -----------       | :---------------------------------------------------|
| raw               | String: the raw unparsed json response              |
| uuid              | String: the universal unique id of the api call     |
| source            | String: the user input                              |
| replies           | Array[String]: all the replies                      |
| action            | Object: the action of the conversation              |
| nextActions       | Array[Object]: the next actions of the conversation |
| memory            | Object: the memory of the conversation              |
| entities          | Array[Entity]: the array of entities                |
| intents           | Array[Object]: all the matched intents              |
| conversationToken | String: the conversation token                      |
| sentiment         | String: the sentiment of the processed input        |
| language          | String: the language of the input                   |
| processing_language | String: the language used to process the input    |
| version           | String: the version of the json                     |
| timestamp         | String: the timestamp at the end of the processing  |
| status            | String: the status of the response                  |

### Methods

#### Get the first reply

| Method        | Params | Return                    |
| ------------- |:------:| :-------------------------|
| reply()       |        | String: the first reply   |

```java
Conversation conversation = client.converseText('YOUR_TEXT');
String reply = conversation.reply();
```

#### Get the first next action

| Method        | Params | Return                        |
| ------------- |:------:| :---------------------------- |
| nextAction()  |        | Action: the first next action |

```java
Conversation conversation = client.converseText('YOUR_TEXT');
Action action = conversation.getAction()
String slug = action.getSlug()
```

#### Join all replies

| Method          | Params         | Return                            |
| --------------- |:--------------:| :---------------------------------|
| joinedReplies() | sep: String    | String: the replies concatenated  |

If there is no sep parameter provided, the replies will be joined with a space.

```java
Conversation conversation = client.converseText(YOUR_TEXT);
String joinedReplies = conversation.joinedReplies();
```

#### Get the memory

| Method          | Params         | Return                           |
| --------------- |:--------------:| :-------------------------------------|
| getMemory()     | key: String    | Array[Entity] || Entity: the memory of the conversation |

If there is no key parameter provided, the entire memory is returned

```java
Conversation conversation = client.converseText('YOUR_TEXT');
Memory memory = conversation.getMemory();
\\you can access to all entities of the memory
Map<String, MemoryEntity> entities = memory.getEntities();
\\you can access to one entity of the memory
MemoryEntity memoryEntity = memory.getEntitites().getEntities().get("nameOfTheEntity");
String raw = memoryEntity.getRaw();
```

#### Sentiment helpers

| Method        | Params | Return                                               |
| ------------- |-------:| :----------------------------------------------------|
| isVPositive() |        | Bool: whether or not the sentiment is very positive  |
| isPositive()  |        | Bool: whether or not the sentiment is positive       |
| isNeutral()   |        | Bool: whether or not the sentiment is neutral        |
| isNegative()  |        | Bool: whether or not the sentiment is negative       |
| isVNegative() |        | Bool: whether or not the sentiment is very negative  |


### Memory Management

The methods below allow you to manage the memory of the current conversation.
You can set a specific value in the memory of your bot, or reset the conversation or the memory.

Please note that those functions are asynchronous, and that they modify the content of the current conversation.

#### Set the memory

| Method          | Params         | Return                           |
| --------------- |:--------------:| :-------------------------------------|
| setMemory()     | Object         | Array[Entity]: the new memory         |

setMemory({ key: {value} })

This method allows you to modify the memory of a conversation.
Please note that you can only set the value that has an existing key in the conversation on the platform.

```java
Conversation conversation = client.converseText('YOUR_TEXT');
MemoryEntity newMemoryEntity = new MemoryEntity("newRaw", "newValue", newConfidence);
conversation.setMemory("entity_name", newMemoryEntity)
```

#### Reset the memory

| Method          | Params         | Return                                |
| --------------- |:--------------:| :-------------------------------------|
| resetMemory()   |                | Array[Entity]: the new memory         |


This method allows you to reset a specific field in the memory of a conversation.
If no key is given, the entire memory will be reset.

```java
Conversation conversation = client.converseText('YOUR_TEXT');
conversation.resetMemory();
```

#### Reset the conversation

| Method          | Params         | Return                           |
| --------------- |:--------------:| :-------------------------------------|
| resetConversation()     |                | Array[Entity]: the API response                |

This method allows you to reset the entire conversation, from its memory to its action already done.

```java
Conversation conversation = client.converseText('YOUR_TEXT');
conversation.resetConversation();
```