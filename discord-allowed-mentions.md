# Ping only the Discord and Fluxer mentions that were asked for

## Description
**Related issue (if applicable):** none found

With `ping=`, only the listed people should be pinged. An existing test says so: `<@111> <@&222> @everyone` in the body "must be ignored". But the payload calls the field `allow_mentions`, while Discord's field is [`allowed_mentions`](https://docs.discord.com/developers/resources/message#allowed-mentions-object). Discord skips the unknown field and falls back to its default, which pings every mention in the message.

**Before:** `discord://id/token/?ping=<@333>` with the body `@everyone the backup failed` pings the whole server.

**After:** it pings user 333 only.

Renaming the field alone would make some messages fail, because the values are now read:

- Discord accepts only `everyone`, `users` and `roles` in `parse`. `@here` is therefore sent as `everyone`, and other names such as `@joe` stay text.
- Fluxer has the same field, but refuses `parse` together with `users` or `roles`. When `@everyone` or `@here` is asked for along with a user or a role, it is told to allow those kinds of mentions instead of the exact IDs.

Messages without `ping=` in text or HTML format are sent as before, without the field.

I checked this against the documentation of both services, not on a live server.

Assisted by Claude Code

## Checklist
* [ ] Documentation ticket created (if applicable): not applicable
* [x] The change is tested and works locally.
* [x] No commented-out code in this PR.
* [x] No lint errors (use `tox -e lint` and optionally `tox -e format`).
* [x] Test coverage added or updated (use `tox -e qa`).

## Testing
```bash
pytest tests/test_plugin_discord.py tests/test_plugin_fluxer.py

# The body names @everyone, but only user 333 should be pinged
apprise -b "@everyone the backup failed" "discord://{WebhookID}/{WebhookToken}/?ping=<@333>"
```
