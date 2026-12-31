# Encrypt the attachment names in Pushover messages

## Description
**Related issue (if applicable):** none found

Pushover takes one attachment per message, so a notification with several files is sent as several messages. From the second file on, the message text is the filename. The same happens to the first file when there is no body.

**Before:** with `key=` set for end-to-end encryption, that filename was sent as plain text, in a request marked `encrypted=1`. The name was readable outside the device, and [Pushover expects every `message` in such a request to be encrypted](https://pushover.net/api#e2ee).

**After:** the filename is encrypted like the other text.

I checked the requests that Apprise makes, not a real device. The attachments themselves aren't encrypted, as before.

Assisted by Claude Code

## Checklist
* [ ] Documentation ticket created (if applicable): not applicable
* [x] The change is tested and works locally.
* [x] No commented-out code in this PR.
* [x] No lint errors (use `tox -e lint` and optionally `tox -e format`).
* [x] Test coverage added or updated (use `tox -e qa`).

## Testing
```bash
pytest tests/test_plugin_pushover.py

apprise -b "Test Message" --attach a.gif --attach b.gif "pover://{UserKey}@{Token}?key={EncryptionKey}"
```
