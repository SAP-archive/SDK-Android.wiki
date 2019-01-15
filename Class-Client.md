# Instantiation

The Client can be instantiated with a token and a language (both optional).

```
Client client = new Client(YOUR_TOKEN, YOUR_LANGUAGE)
```

# Attributes

An instance of the Client class provides each of the following attributes:

| Attributes    | Type                                                              |
| -----------   | :-----------------------------------------------------------------|
| token         | String: the request token from the SAP Conversational AI platform             |
| language      | String: the default language used to make the requests to the API |

# Methods

## Text Converse

textConverse(text, options = { token: YOUR_TOKEN, language: YOUR_LANGUAGE, conversationToken: YOUR_CONVERSATION_TOKEN, memory: YOUR_MEMORY})


If you pass a token or a language in the options parameter, it will override your default client language or token.

```
Conversation conversation = client.request.doTextConverse(YOUR_TEXT)
```

__If a language is provided:__ the language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used.

__If no language is provided:__ the language of the text is detected and is used for processing if your bot has expressions for it, else your bot's primary language is used for processing.

## Text Request
textRequest(text)

```javascript
Reponse reponse = client.textRequest(YOUR_TEXT)
```


__If a language is provided:__ the language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used.

__If no language is provided:__ the language of the text is detected and is used for processing if your bot has expressions for it, else your bot's primary language is used for processing.


## File Request

fileRequest(file)


__file format: .wav__

```
client.fileRequest('myFile.wav')
```


__If a language is provided:__
Your bot's primary language is used for processing as we do not provide language detection for speech.

__If no language is provided:__
The language you've given is used for processing if your bot has expressions for it, else your bot's primary language is used