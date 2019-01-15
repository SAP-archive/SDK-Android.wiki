# SAP Conversational AI - SDK Android

SAP Conversational AI official SDK in Android

## Synospis

This module is a wrapper around the [SAP Conversational AI](https://cai.tool.sap) API, and allows you to:
* [Analyse your text](https://github.com/SAPConversationalAI/SDK-NodeJS/wiki/Analyse-text)
* [Manage your conversation](https://github.com/SAPConversationalAI/SDK-NodeJS/wiki/Build-your-bot)
* [Receive and send messages](https://github.com/SAPConversationalAI/SDK-NodeJS/wiki/Build-your-bot)

## Installation

Just update your build.gradle files:

In your module:
```gradle
dependencies {
  compile 'ai.sapcai.sdk_android:sdk-android:4.0.0'
}
```

You can now use the SDK in your code.

```java
Client client = new Client(YOUR_TOKEN);
```

## More

You can view the whole API reference at [cai.tool.sap/docs/api-reference](https://cai.tool.sap/docs/api-reference).