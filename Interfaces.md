# CLI

Chloe can also be used as a command line interface. This is useful for testing purposes.

```bash
./chloe <command>
```

## Support

| **Feature**      | **Supported** |
|------------------|---------------|
| Completion       | Yes           |
| Image Generation | Yes           |
| Text-to-Speech   | Yes           |
| Transcription    | No            |

## Commands

The following commands are available:

- **complete** [args] - Complete the given text using OpenAI's ChatGPT
- **generate** [args] - Generate an image using DALL-E
- **tts** [args]- Converts text to speech
- **forget** - Wipe all context and reset the conversation with the bot

## REPL

If you call complete without any arguments, it will start a REPL.

```bash
./chloe complete
```

[complete.webm](https://user-images.githubusercontent.com/242529/226281153-152b77c3-4d1f-4d22-bb04-41a39cdd740b.webm)

# Discord

Chloe can be used as a Discord bot. To use it, you need to create a bot and set
the `CHLOE_DISCORD_TOKEN` environment variable.

1. Invite your bot to a server (try [this page](https://discordapi.com/permissions.html))
2. Just chat.

Chloe should automatically detect what you want to do and respond accordingly, including generating
images and voice messages.

## Support

| **Feature**      | **Supported** |
|------------------|---------------|
| Completion       | Yes           |
| Image Generation | Yes           |
| Text-to-Speech   | Yes           |
| Transcription    | No            |

## Commands

The following commands are available via DM:

- **/forget** - Wipe all context and reset the conversation with the bot
- **/generate** - Generate an image using DALL-E
- **/tts** - Converts text to speech

## Configuration

| Environment Variable                        | Default Value   | Description                                                                                                                                           | Options            |
|---------------------------------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| CHLOE_DISCORD_TOKEN                         |                 | Discord bot token                                                                                                                                     |                    |
| CHLOE_DISCORD_IMAGE_COUNT                   | 4               | Number of images to generate when the user asks for an image                                                                                          | Between 1 and 10   |
| CHLOE_DISCORD_ONLY_MENTION                  | true            | Whether the bot should only respond to mentions                                                                                                       | true<br/>false     |
| CHLOE_DISCORD_RANDOM_STATUS_UPDATE_INTERVAL | 1m              | Interval between random status updates, set to 0 to disable                                                                                           |                    |
| CHLOE_DISCORD_STREAM_MESSAGES               | false           | Whether to stream messages as they are generated (not recommended)                                                                                    | true<br/>false     |
| CHLOE_DISCORD_STREAM_FLUSH_INTERVAL         | 500ms           | Interval between flushing the stream buffer                                                                                                           |                    |
| CHLOE_DISCORD_SEND_PROCESSING_MESSAGE       | false           | Whether to send a processing message placeholder while the bot is generating it's response, defaults to true if CHLOE_DISCORD_STREAM_MESSAGES is true | true<br/>false     |
| CHLOE_DISCORD_PROCESSING_MESSAGE            | ↻ Processing... | Message to send as a placeholder while the bot is generating it's response                                                                            |                    |
| CHLOE_DISCORD_MAX_MESSAGE_LENGTH            | 2000            | Maximum length of a message                                                                                                                           | Between 1 and 2000 |

# HTTP

Chloe can be used as an HTTP server. By default, it will listen on port `8080`. You can change
this by setting the `PORT` environment variable.

## Support

| **Feature**      | **Supported** |
|------------------|---------------|
| Completion       | Yes           |
| Image Generation | Yes           |
| Text-to-Speech   | Yes           |
| Transcription    | No            |

## Authentication

To interact with the HTTP API, you'll need to provide an `Authorization` header with a valid Bearer
token.

To create a token, you can run the `create-api-key` command for your user.

First, get your user ID:

```
$ ./chloe list-users

╭───┬────────────┬───────────┬───────────────┬─────────┬───────────────────────────────────╮
│ # │ FIRST NAME │ LAST NAME │ USERNAME      │ MODE    │            EXTERNAL IDS           │
│   │            │           │               │         ├──────────────┬────────────────────┤
│   │            │           │               │         │ INTERFACE    │ ID                 │
├───┼────────────┼───────────┼───────────────┼─────────┼──────────────┼────────────────────┤
│ 1 │ Kamus      │ Hadenes   │ Kamus Hadenes │ default │ discord      │ XPTO               │
├───┼────────────┼───────────┼───────────────┤         ├──────────────┼────────────────────┤
│ 2 │ User       │ CLI       │ cli           │         │ cli          │ cli                │
╰───┴────────────┴───────────┴───────────────┴─────────┴──────────────┴────────────────────╯
```

Take note of the `#` column, which is the user ID.

If your user isn't there, you can talk to the bot through any interface except CLI and it will be
created automatically.

Otherwise, you can use the `create-user` command to create a new user.

Then, create a new API key for your user:

```bash
$ ./chloe create-api-key <user_id>

6d011998e67fa56494d822abe4e4b4c22838fa5488c60fdb05488fcb42365606

```

You can now use this token to interact with the HTTP API by providing it in the `Authorization`
header like so:

```
Authorization: Bearer <token>
```

## Endpoints

The following endpoints are available:

### POST /api/complete

This endpoint will complete the given text using OpenAI's ChatGPT.

**Request**

```json
{
  "content": "Hello, Chloe!"
}
```

**Response**

#### Text

If the response is a text (the default), you'll receive a streamed response. You can use curl's `-N`
flag to receive the text as it's generated.

```bash
curl -N -X POST -H "Content-Type: application/json" -d '{"content": "Hello, Chloe!"}' http://localhost:8080/api/complete
```

```
Hello Henrique! How can I assist you today?
```

#### Image

In case the Chain of Thought detects the user wants to generate an image, you'll receive the PNG
image as a response.

```bash
curl -N -X POST -H "Content-Type: application/json" -d '{"content": "show me a picture of a cat"}' http://localhost:8080/api/complete
```

![show me a picture of a cat](../.github/resources/images/cat.png)

#### Audio

In case the Chain of Thought detects the user wants to convert text to speech, you'll receive the
MP3 audio as a response.

```bash
curl -N -X POST -H "Content-Type: application/json" -d '{"content": "Say out loud: Hello, my name is Chloe!"}' http://localhost:8080/api/complete
```

https://user-images.githubusercontent.com/242529/226274960-9086191d-4267-476e-8c0f-f3a449bfac53.mp4

## HTTP Configuration

| Environment Variable | Default Value | Description      | Options |
|----------------------|---------------|------------------|---------|
| CHLOE_HTTP_HOST      | 0.0.0.0       | HTTP server host |         |
| CHLOE_HTTP_PORT      | 8080          | HTTP server port |         |

# Slack

Chloe can be used as a Slack bot. To use it, you need to create a bot and set
both the `CHLOE_SLACK_TOKEN` and `CHLOE_SLACK_APP_LEVEL_TOKEN` environment variables.

Chloe uses Slack [Socket Mode](https://api.slack.com/apis/connections/socket), which means you don't
need to expose your bot to the internet. The provided manifest will create a bot with the required
scopes and configurations.

1. Create your app at https://api.slack.com/apps using the
   provided [manifest](https://github.com/kamushadenes/chloe/blob/main/docs/files/slack_manifest.json).
2. Copy the bot token and the app level token to the environment variables.
3. Just chat.

Chloe should automatically detect what you want to do and respond accordingly, including generating
images and voice messages.

## Support

| **Feature**      | **Supported** |
|------------------|---------------|
| Completion       | Yes           |
| Image Generation | Yes           |
| Text-to-Speech   | Yes           |
| Transcription    | No            |

## Commands

The following commands are available via DM:

- **/forget** - Wipe all context and reset the conversation with the bot
- **/generate** - Generate an image using DALL-E
- **/tts** - Converts text to speech

## Configuration

| Environment Variable                | Default Value   | Description                                                                                                                                         | Options            |
|-------------------------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| CHLOE_SLACK_TOKEN                   |                 | Slack bot token                                                                                                                                     |                    |
| CHLOE_SLACK_APP_LEVEL_TOKEN         |                 | Slack bot app level token                                                                                                                           |                    |
| CHLOE_SLACK_IMAGE_COUNT             | 4               | Number of images to generate when the user asks for an image                                                                                        | Between 1 and 10   |
| CHLOE_SLACK_ONLY_MENTION            | true            | Whether the bot should only respond to mentions                                                                                                     | true<br/>false     |
| CHLOE_SLACK_STREAM_MESSAGES         | false           | Whether to stream messages as they are generated (not recommended)                                                                                  | true<br/>false     |
| CHLOE_SLACK_STREAM_FLUSH_INTERVAL   | 500ms           | Interval between flushing the stream buffer                                                                                                         |                    |
| CHLOE_SLACK_SEND_PROCESSING_MESSAGE | false           | Whether to send a processing message placeholder while the bot is generating it's response, defaults to true if CHLOE_SLACK_STREAM_MESSAGES is true | true<br/>false     |
| CHLOE_SLACK_PROCESSING_MESSAGE      | ↻ Processing... | Message to send as a placeholder while the bot is generating it's response                                                                          |                    |
| CHLOE_SLACK_MAX_MESSAGE_LENGTH      | 2000            | Maximum length of a message                                                                                                                         | Between 1 and 2000 |

# Telegram

Chloe can be used as a Telegram bot. To use it, you need to create a bot using
the [BotFather](https://t.me/botfather) and set the `CHLOE_TELEGRAM_TOKEN` environment variable to
the
token provided by the BotFather.

1. Start a conversation with your bot
2. Just chat.

Chloe should automatically detect what you want to do and respond accordingly, including
images and voice messages. You can also send voice messages, and it will convert them to text and
respond accordingly.

## Support

| **Feature**      | **Supported** |
|------------------|---------------|
| Completion       | Yes           |
| Image Generation | Yes           |
| Text-to-Speech   | Yes           |
| Transcription    | Yes           |

## Commands

The following commands are available:

- **/forget** - Wipe all context and reset the conversation with the bot
- **/generate** - Generate an image using DALL-E
- **/tts** - Converts text to speech
- **/action** - Performs an action

## Configuration

| Environment Variable                   | Default Value   | Description                                                                                                                                            | Options            |
|----------------------------------------|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|
| CHLOE_TELEGRAM_TOKEN                   |                 | Telegram bot token                                                                                                                                     |                    |
| CHLOE_TELEGRAM_IMAGE_COUNT             | 4               | Number of images to generate when the user asks for an image                                                                                           | Between 1 and 10   |
| CHLOE_TELEGRAM_STREAM_MESSAGES         | false           | Whether to stream messages as they are generated (not recommended)                                                                                     | true<br/>false     |
| CHLOE_TELEGRAM_STREAM_FLUSH_INTERVAL   | 500ms           | Interval between flushing the stream buffer                                                                                                            |                    |
| CHLOE_TELEGRAM_SEND_PROCESSING_MESSAGE | false           | Whether to send a processing message placeholder while the bot is generating it's response, defaults to true if CHLOE_TELEGRAM_STREAM_MESSAGES is true | true<br/>false     |
| CHLOE_TELEGRAM_PROCESSING_MESSAGE      | ↻ Processing... | Message to send as a placeholder while the bot is generating it's response                                                                             |                    |
| CHLOE_TELEGRAM_MAX_MESSAGE_LENGTH      | 4096            | Maximum length of a message                                                                                                                            | Between 1 and 4096 |

## Examples

Here, Chloe understands that I want an image of a cat and responds with one. It also understands
when I ask it to give the cat a cute yellow hat, and it preserves the context of the previous image.

![show me a picture of a cat](../.github/resources/images/telegram.png)

You can see how Chloe reasons about the context and understands what I want to do.

![log](../.github/resources/images/log.png)

Here, Chloe says "Beware of the dog, the cat is shady too". I then ask (in a voice message) for it
to show me a picture of what she just said, and she generates relevant images.

![show me a picture of what you just said](../.github/resources/images/telegram2.png)

# iOS

Chloe isn't REALLY implemented for iOS, but I created a Shortcut based
on [this one](https://www.icloud.com/shortcuts/c700aede703b49218244132a0cec4864) using OpenAI and
Google's TTS engine using the same default prompt Chloe have.

In the future, I'll change this shortcut to talk to Chloe's HTTP interface, so you can leverage all
the features Chloe has.

## Setup

Just click the link below from your iOS device.

<a href="https://www.icloud.com/shortcuts/b9f8344df2d142f487391f9f3a0b0efd"><img alt="Chloe Shortcut" src="https://img.shields.io/badge/-Download%20Chloe%20Shortcut-000000?style=for-the-badge&logo=apple&logoColor=ffffff" /></a>

When you first add it, it's going to ask you about your name, the default greeting phrase,
your [OpenAI API key](https://platform.openai.com/), and
your [Google Cloud API key](https://cloud.google.com/docs/authentication/api-keys).

To invoke the shortcut, you can either say `Hey Siri, Hey Chloe` or create a shortcut on your home
screen.

You can also change the shortcut name to whatever you want, and that will change the invocation
phrase as well.
