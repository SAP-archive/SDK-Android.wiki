# Recast.AI - SDK Android

Recast.AI official SDK in Android

## Synospis

This module is a wrapper around the [Recast.AI](https://recast.ai) API, and allows you to:
* [Analyse your text](https://github.com/RecastAI/SDK-NodeJS/wiki/Analyse-text)
* [Manage your conversation](https://github.com/RecastAI/SDK-NodeJS/wiki/Build-your-bot)
* [Receive and send messages](https://github.com/RecastAI/SDK-NodeJS/wiki/Build-your-bot)

## Installation

Just update your build.gradle files:

In your module:
```gradle
dependencies {
		compile 'ai.recast.sdk_android:sdk-android:3.0.0'
}

You can now use the SDK in your code.

#### Usage

Using the entire SDK:
```
var recastai = require('recastai')

var client = new recastai('YOUR_TOKEN')
```

Extracting one single API:
```
var recastai = require('recastai')

var converse = new recastai.converse('YOUR_TOKEN')
```

## More

You can view the whole API reference at [man.recast.ai](https://man.recast.ai).