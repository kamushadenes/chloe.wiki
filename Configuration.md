There are several defaults defined in the `config` package, including things like database
connection string, generated image sizes and timeouts. Those can be overridden by setting the
relevant environment variables.

Of those, the only required one is the `OPENAI_API_KEY` environment variable. You can get one by
signing up for an account at [OpenAI](https://platform.openai.com/).

Configuration documentation is separated in several files. Check
the [docs folder](https://github.com/kamushadenes/chloe/tree/main/docs) for a full list.

# Database

Chloe uses GORM as its ORM, so you can use any database supported by GORM.

Currently, the drivers for PostgreSQL, MySQL, SQLite, and SQL Server are implemented, but you
can [ask for another driver](https://github.com/kamushadenes/chloe/issues/new?assignees=kamushadenes&labels=feature&template=feature_request.md&title=%5BFEATURE%5D+)
as the implementation should be trivial.

| Environment Variable | Default Value | Description                                                                                           | Options                                     |
|----------------------|---------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------|
| CHLOE_DB_DRIVER      | sqlite        | Database driver to use                                                                                | postgres<br/>mysql<br/>sqlite<br/>sqlserver |
| CHLOE_DB_DSN         | chloe.db      | Database connection string, refer to the [docs](https://gorm.io/docs/connecting_to_the_database.html) |                                             |
| CHLOE_DB_MAX_IDLE    | 2             | Maximum number of idle connections                                                                    |                                             |
| CHLOE_DB_MAX_OPEN    | 10            | Maximum number of open connections                                                                    |                                             |

# Miscellaneous

| Environment Variable         | Default Value | Description                           | Options |
|------------------------------|---------------|---------------------------------------|---------|
| CHLOE_TEMP_DIR               | <generated>   | Temporary directory for storing files |         |
| CHLOE_COST_TRACKING_INTERVAL | 5m            | Interval for cost tracking messages   |         |

# OpenAI

OpenAI is the main AI provider for Chloe. It is used for all the AI-related features, such as
image generation, summarization, moderation, etc.

The `OPENAI_API_KEY` variable is required for Chloe to work.

### Azure support

Chloe also supports Azure's version of OpenAI. To use it, set the `CHLOE_USE_AZURE` environment
variable to true, as well as filling `CHLOE_AZURE_API_VERSION`, `CHLOE_AZURE_BASE_URL`
and `CHLOE_AZURE_ENGINE` appropriately.

## Configuration

| Environment Variable                | Default Value               | Description                                                                                                                                                                                                                        | Options                                                                                                         |
|-------------------------------------|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| OPENAI_API_KEY                      |                             | OpenAI API key, required                                                                                                                                                                                                           |                                                                                                                 |
| CHLOE_MAX_TOKENS_GPT35Turbo         | 4096                        | Maximum number of tokens GPT-3.5 Turbo is capable of holding                                                                                                                                                                       |                                                                                                                 |
| CHLOE_MAX_TOKENS_GPT4               | 8000                        | Maximum number of tokens GPT-4 is capable of holding                                                                                                                                                                               |                                                                                                                 |
| CHLOE_MAX_TOKENS_GPT432K            | 32000                       | Maximum number of tokens GPT-4 32K is capable of holding                                                                                                                                                                           |                                                                                                                 |
| CHLOE_MIN_REPLY_TOKENS              | 500                         | Minimum number of tokens that should be available to reply with                                                                                                                                                                    |                                                                                                                 |
| CHLOE_MODEL_COMPLETION              | gpt-3.5-turbo               | Model to use for completion requests                                                                                                                                                                                               | Refer to the [docs](https://platform.openai.com/docs/api-reference/completions/create#completions/create-model) |
| CHLOE_MODEL_CHAIN_OF_THOUGHT        | gpt-3.5-turbo               | Model to use for chain of thought analysis                                                                                                                                                                                         | Refer to the [docs](https://platform.openai.com/docs/api-reference/completions/create#completions/create-model) |
| CHLOE_MODEL_SUMMARIZATION           | gpt-3.5-turbo               | Model to use for summarization                                                                                                                                                                                                     | Refer to the [docs](https://platform.openai.com/docs/api-reference/completions/create#completions/create-model) |
| CHLOE_MODEL_TRANSCRIPTION           | whisper-1                   | Model to use for audio transcription requests                                                                                                                                                                                      | Refer to the [docs](https://platform.openai.com/docs/api-reference/audio/create#audio/create-model)             |
| CHLOE_MODEL_MODERATION              | text-moderation-latest      | Model to use for message content moderation requests                                                                                                                                                                               | Refer to the [docs](https://platform.openai.com/docs/api-reference/moderations/create#moderations/create-model) |
| CHLOE_ENABLE_MESSAGE_MODERATION     | true                        | Whether to moderate messages                                                                                                                                                                                                       | true<br/>false                                                                                                  |
| CHLOE_IMAGE_GENERATION_SIZE         | 1024x1024                   | Size of generated images                                                                                                                                                                                                           | 256x256<br/>512x512<br/>1024x1024                                                                               |
| CHLOE_IMAGE_EDIT_SIZE               | 1024x1024                   | Size of generated image edits                                                                                                                                                                                                      | 256x256<br/>512x512<br/>1024x1024                                                                               |
| CHLOE_IMAGE_VARIATION_SIZE          | 1024x1024                   | Size of generated image variations                                                                                                                                                                                                 | 256x256<br/>512x512<br/>1024x1024                                                                               |
| CHLOE_MESSAGES_TO_KEEP_FULL_CONTENT | 4                           | To increase context, the bot summarizes messages in the background using Extreme TLDR. This setting controls how many of the most recent messages it should keep the full content of in order to provide a better user experience. |                                                                                                                 |
| CHLOE_USE_AZURE                     | false                       | Whether to use Azure's version of OpenAI                                                                                                                                                                                           | true<br/>false                                                                                                  |
| CHLOE_AZURE_API_VERSION             | 2023-03-15-preview          | Azure API version to use                                                                                                                                                                                                           |                                                                                                                 |
| CHLOE_AZURE_BASE_URL                | api.cognitive.microsoft.com | Azure base URL to use                                                                                                                                                                                                              |                                                                                                                 |
| CHLOE_AZURE_ENGINE                  |                             | Azure engine to use                                                                                                                                                                                                                |                                                                                                                 |

# Timeouts

Chloe has a number of timeouts that can be configured. These are all set to sensible defaults, but
you may want to change them depending on your use case.

| Environment Variable           | Default Value | Description                           | Options |
|--------------------------------|---------------|---------------------------------------|---------|
| CHLOE_TIMEOUT_COMPLETION       | 60s           | Timeout for completion requests       |         |
| CHLOE_TIMEOUT_CHAIN_OF_THOUGHT | 60s           | Timeout for chain of thought analysis |         |
| CHLOE_TIMEOUT_TRANSCRIPTION    | 120s          | Timeout for transcription requests    |         |
| CHLOE_TIMEOUT_MODERATION       | 60s           | Timeout for moderation requests       |         |
| CHLOE_TIMEOUT_IMAGE_GENERATION | 120s          | Timeout for image generation requests |         |
| CHLOE_TIMEOUT_IMAGE_EDIT       | 120s          | Timeout for image edit requests       |         |
| CHLOE_TIMEOUT_IMAGE_VARIATION  | 120s          | Timeout for image variation requests  |         |
| CHLOE_TIMEOUT_TTS              | 10s           | Timeout for TTS requests              |         |
| CHLOE_TIMEOUT_SLOWNESS_WARNING | 5s            | Timeout for slowness warning messages |         |
