An instance of the Memory class is instantiated by the Conversation constructors.

# Attributes

| Attributes  | Description                                                                   |
| ----------- |:------------------------------------------------------------------------------|
| entities    | Map<String, MemoryEntity>: the entities present in the conversation memory    |


```
// With the textConverse method
Conversation conversation = client.textConverse(YOUR_TEXT);
Memory memory = conversation.getMemory();
```