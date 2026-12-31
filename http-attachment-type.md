# Drop the parameters from the type of a web attachment

## Description
**Related issue (if applicable):** none found

Web servers often send a type with parameters, such as `Content-Type: text/csv; charset=utf-8`. `AttachHTTP` kept that whole text as the MIME type.

**Before:**

- A URL without a filename, such as `https://example.com/export?id=1`, is attached as `apprise-attachment.obj`, because no extension is known for `text/csv; charset=utf-8`.
- SendGrid refuses the whole email, since [an attachment type can't contain `;`](https://www.twilio.com/docs/sendgrid/api-reference/mail-send/errors).
- Services that look the type up in a list, such as VK, MAX and WAHA, don't recognize a picture whose type has a parameter.

**After:** the type is `text/csv` and the file is `apprise-attachment.csv`.

One thing is lost: an `email://` attachment no longer repeats the charset the web server gave. Attachments read from a local file never had one.

Assisted by Claude Code

## Checklist
* [ ] Documentation ticket created (if applicable): not applicable
* [x] The change is tested and works locally.
* [x] No commented-out code in this PR.
* [x] No lint errors (use `tox -e lint` and optionally `tox -e format`).
* [x] Test coverage added or updated (use `tox -e qa`).

## Testing
```bash
pytest tests/test_attach_http.py

# Any URL that answers with a charset and has no filename in its path
apprise -b "Test Message" --attach "https://example.com/" "mailto://..."
```
