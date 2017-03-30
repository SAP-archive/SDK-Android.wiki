An instance of the Action class is instantiated either by the Conversation constructors.

# Attributes

Each of the following methods corresponds to a Entity attribute

| Attributes  | Description                                                   |
| ----------- |:--------------------------------------------------------------|
| slug        | String: the name of the action                                |
| done        | Boolean: indicate if the action is done or not                |
| reply       | String: the reply for this action                             |

In addition to those methods, more attributes are generated depending of the nature of the entity.
The full list can be found there: [man.recast.ai](https://man.recast.ai/#list-of-entities)

```
// With the textConverse method
Conversation conversation = client.textConverse(YOUR_TEXT);
Action action = conversation.getAction();
```