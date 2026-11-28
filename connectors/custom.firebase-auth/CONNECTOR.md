# Firebase Authentication

- `custom.firebase-auth` connects Muse to Firebase Authentication (Identity Toolkit) through its REST API. It authenticates with the registered `api_key` credential (the Firebase project's Web API key) and calls only `identitytoolkit.googleapis.com` and `securetoken.googleapis.com`.

- This connector is its own credential group, per 星野's design rule of 2026-11-26: Firebase user authentication is managed separately from every other API (Gemini API is `custom.gemini`; other Google APIs get their own groups), aligned with Google's own API and auth-key issuance system. The module is designed to be detachable: nothing else depends on it, and it depends on nothing else.

- Helpers live in `~/workspace/custom-connectors/custom.firebase-auth/bin/firebase_auth.py`.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect.

```json
{
  "provider": "firebase-auth",
  "auth_scheme": "api_key",
  "placement": "custom_header:x-goog-api-key",
  "api_hosts": ["identitytoolkit.googleapis.com", "securetoken.googleapis.com"]
}
```

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement matches. Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

- When copying the key from the Firebase console's SDK config snippet, the value is shown inside quotation marks. Enter the bare value only: strip the leading and trailing quotation marks (星野's finding, 2026-11-26). Verified the same day: after disconnecting in Settings and re-registering with the bare value, an anonymous sign-in through this connector succeeded; entries carrying the quotation marks had been rejected with "API key not valid".

## Operations

- Look up the account behind an ID token (read-only):

```text
python3 ~/workspace/custom-connectors/custom.firebase-auth/bin/firebase_auth.py lookup --id-token <token>
```

- Anonymous sign-in (creates an anonymous account in the Firebase project; only run when the user asks for it):

```text
python3 ~/workspace/custom-connectors/custom.firebase-auth/bin/firebase_auth.py sign-in-anonymously
```

## Limits

- A Firebase ID token is not a Google account session. This connector does not sign Muse into Google services such as NotebookLM; NotebookLM has no public API for a personal account and its handoff stays the Drive-plus-browser route (see the `notebooklm_handoff` skill), which uses this connector only as the credential-box pattern example.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
