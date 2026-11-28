# Grok

- `custom.grok` connects Muse to Grok through the xAI API. It authenticates with the registered `api_key` credential as a bearer header and calls only `api.x.ai`.

- The helper is `~/workspace/custom-connectors/custom.grok/bin/grok_api.py`. It lists models and asks Grok through the Responses API, with an optional server-side `x_search` tool.

- The xAI account was created on 2026-11-27 by signing in with X as @tudoijp. Its team kept the default name and the Business attribute, and its API key is the rotated value of the auto-issued Default API Key.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect:

```json
{
  "provider": "grok",
  "auth_scheme": "api_key",
  "placement": "bearer_header",
  "api_hosts": ["api.x.ai"]
}
```

- Before the first change in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.grok/bin/grok_api.py models
```

- If the registered value is ever wrong, the form shows as already added and cannot take a new value. Have the user disconnect Grok once in the app settings, then issue a fresh registration link and have them paste the new value.

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## List models

- Read the models the account may use. This is the harmless verification read:

```text
python3 ~/workspace/custom-connectors/custom.grok/bin/grok_api.py models
```

- With a valid key and a funded team it returns status 200 and the model list. Verified on 2026-11-28 after the team was funded, when it returned the live model catalog.

## Ask Grok

- Ask a question through the Responses API with the model `grok-4.7`:

```text
python3 ~/workspace/custom-connectors/custom.grok/bin/grok_api.py ask "question"
```

- Add `--search` before the question to attach the server-side `x_search` tool, which searches X posts:

```text
python3 ~/workspace/custom-connectors/custom.grok/bin/grok_api.py ask --search "query"
```

- Verified on 2026-11-28 with the funded team. One run with `--search` executed the `x_search` tool eight times and returned an answer for the @tudoijp recent-posts query at a cost of about $0.085. The answer confirmed the account and reported no recent posts, and it is recorded as unverified material in the X investigation workflow ledger.

## Recover from errors

- A 400 response with `Incorrect API key provided` means the registered value is not an xAI API key. Re-register the correct key by the disconnect and fresh link route under Connect.

- A 403 response with `permission-denied` and a message about having no credits or licenses means the key was accepted and the team balance is zero. Stop and leave the credit purchase to the user, because buying credits is a money decision.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- Usage is pay-as-you-go from prepaid team credits, and the documented minimum credit purchase is $5. Creating additional named API keys also requires credits first.

- An API key value is shown only once at issue or rotation and cannot be viewed or copied again in the console. If the clipboard copy is lost before registration, rotate the key and copy the new value at once.

- The helper cannot post to X or change anything in the xAI account. It only reads models and asks questions.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
