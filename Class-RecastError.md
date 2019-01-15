# Instantiation

A SapcaiError class is thrown when receiving an non-200 response from SAP Conversational AI by the textConverse, textRequest and fileRequest [Client](https://github.com/SAPConversationalAI/SDK-Android/wiki/Class-Client) methods. This error can also be thrown by the static methods setMemory, resetMemory, and resetConversation of the Conversation methods.

As it inherits from Error, it implements the default Error methods.