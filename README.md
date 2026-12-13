# telegram

A typed client of the [Telegram Bot API](https://core.telegram.org/bots/api) for Okkama: messages, commands,
inline keyboards and their callbacks, documents and file downloads, updates by long polling or by webhook. Pure
Okkama over std's HTTP client (0.7.5 or later); no native code.

```typescript
let bot = TelegramBot(token: Environment().text("TELEGRAM_BOT_TOKEN"));
let polling = UpdatePolling(bot: bot);
loop {
    let updates = await polling.next();
    for updates -> update {
        if update.kind() == UpdateKind.message {
            await bot.send(chat: update.message().chat(), text: "you said: " + update.message().text());
        }
    }
}
```

## Installation

```toml
[dependencies]
telegram = { path = "../okkama-telegram-bot", version = "0.1.0" }
```

with this repository checked out beside your project; `blade sync` installs it into `pkg/telegram`.

## The client

`TelegramBot(token:, base:, client:)`: `base` is `https://api.telegram.org` unless you run a local Bot API server or
a test fake; `client` is any `Exchanging` (std's `HttpClient()` by default). Every call is one POST of a JSON body to
`/bot<token>/<method>`.

| Call | Bot API method |
|---|---|
| `me()` | `getMe` |
| `send(chat:, text:, keyboard:, parse_mode:, reply_to:)` | `sendMessage`, with an inline keyboard of `InlineRow`s of `InlineButton(text:, data:)` (callback data, 1–64 bytes) or `InlineButton(text:, url:, link: true)` |
| `answer(callback:, text:)` | `answerCallbackQuery` |
| `document(chat:, name:, bytes:, caption:)` | `sendDocument` (multipart/form-data) |
| `file(file_id)`, `download(file)` | `getFile` and the file URL |
| `updates(offset:, timeout:, limit:)` | `getUpdates` |
| `webhook(url, secret)`, `no_webhook()` | `setWebhook`, `deleteWebhook` |
| `call(method, parameters)` | any other method, its `result` as `Json` |

`TelegramChat(id)` or `TelegramChat("@channel")` names a chat. Updates, messages, callbacks, users and files are
read through their actions (`update.kind()`, `message.command_name()`, `callback.data()`, …); an object that is not
what the Bot API documents is `TelegramFailure.malformed`.

## Failures

`TelegramFailure`:

- `api(code, description)`: `ok: false`, with Telegram's error code and description;
- `rate_limited(retry_after)`: HTTP 429; wait that many seconds before the next call (the quickstart does);
- `unauthorized`: HTTP 401, a wrong or revoked token;
- `forbidden`: a webhook delivery without the secret;
- `malformed(reason)`.

The token appears only in request URLs, never in a failure or a line this package writes.

## Updates

**Long polling.** `UpdatePolling(bot:, timeout:)` asks `getUpdates` for the updates after the last one it saw (the
offset moves to the last id + 1, which also acknowledges them to Telegram) and gives each update once: an update
Telegram sends again, for example after a lost acknowledgement, is dropped (the last 1000 ids are remembered).

**Webhook.** `bot.webhook(url, secret)` registers your HTTPS endpoint with a secret token of at least 16 characters.
In your handler, `TelegramWebhook(secret).update(header, body)` compares the `X-Telegram-Bot-Api-Secret-Token`
header with the secret in constant time before reading the body, and answers `TelegramFailure.forbidden` otherwise.
Answer Telegram with 200 quickly and process the update after; deduplicate by `update.id()` if your processing can
be retried.

## Quickstart

`examples/quickstart.ok` is an echo bot by long polling: `/start` answers with a button, a press is acknowledged,
other text is echoed as a reply, and a `rate_limited` failure waits for `retry_after`.

```sh
TELEGRAM_BOT_TOKEN=123:abc blade run
```

`TELEGRAM_API_BASE` points it at another Bot API server and `TELEGRAM_POLLS=N` stops it after N polls; the tests
use both against the fake.

## Tests

```sh
scripts/okkama-tests.sh
```

It makes a clean Blade project with a copy of this repository, builds the quickstart, runs it for three polls
against the fake Bot API of `tests/fake.ok` (served by `tools/fake_server.ok` on 127.0.0.1) and compares its output,
then runs the suites: typed answers and the JSON sent, rate limits, API errors and a wrong token, long polling with
a repeated update, multipart documents and file downloads. Only 127.0.0.1 is contacted and no real token is used.

A live smoke is opt in and yours to run: create a test bot with @BotFather, never use a production bot, and run the
quickstart with its token in a private chat.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or <https://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/licenses/MIT>)

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this package by you,
as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.
