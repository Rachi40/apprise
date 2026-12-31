# Keep the filename and type of Signal attachments

## Description
**Related issue (if applicable):** none found

**Before:** `signal://` sends attachments as bare base64. The Signal API server then makes up a name, so `report.pdf` arrives as something like `0b7c6c1e-….pdf`, and several files can't be told apart.

**After:** the file arrives as `report.pdf`.

The server accepts `data:<MIME-TYPE>;filename=<FILENAME>;base64,<DATA>` in `base64_attachments` for this ([its API description](https://bbernhard.github.io/signal-cli-rest-api/)).

Names with spaces or accents need care. Since v0.102 the server reads this text as MIME parameters and refuses such a name when it is not encoded, while older servers would keep the quotes as part of the name. So:

- A plain name is sent as `filename=report.pdf`, which every version reads.
- Any other name is sent as `filename*=utf-8''my%20report.pdf`. v0.102 and newer decode it. Older ones skip it and make up a name, as they do today.
- `/` and `\` in a name become `_`, because the server refuses a name that holds a path.

I checked the encoded names with Go's `mime.ParseMediaType`, which the server uses, but didn't send to a real Signal account.

Assisted by Claude Code

## Checklist
* [ ] Documentation ticket created (if applicable): not applicable
* [x] The change is tested and works locally.
* [x] No commented-out code in this PR.
* [x] No lint errors (use `tox -e lint` and optionally `tox -e format`).
* [x] Test coverage added or updated (use `tox -e qa`).

## Testing
```bash
pytest tests/test_plugin_signal.py

apprise -b "Test Message" --attach "my report.pdf" "signal://localhost:8080/{FromPhoneNo}/{ToPhoneNo}"
```
