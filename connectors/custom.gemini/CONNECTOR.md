# Gemini

- `custom.gemini` connects Muse to Gemini through its REST API. It authenticates with the registered `api_key` credential and calls only `generativelanguage.googleapis.com`.

- **Standard route since 2026-11-26 (星野's instruction):** Gemini calls go through Google's official Gemini API CLI (`gemini-api`, github.com/google-gemini/gemini-api-cli, v0.5.0, binary at `~/.local/bin/gemini-api`, installed from the official GitHub release with checksum verified). Run it only through the wrapper `~/workspace/custom-connectors/custom.gemini/bin/gemini-api-run.py`, which fetches the Secure Vault surrogate at run time and passes it to the CLI process as `GEMINI_API_KEY` for that invocation only. The key is never written into a skill, helper, or file, and never passed directly to a skill.

- The old direct-REST helper `~/workspace/custom-connectors/custom.gemini/bin/gemini.py` is retired: do not use it for new work (kept on disk only as a record of the previous route).

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect.

```json
{
  "provider": "gemini",
  "auth_scheme": "api_key",
  "placement": "custom_header:x-goog-api-key",
  "api_hosts": ["generativelanguage.googleapis.com"]
}
```

- Before the first change in a conversation, prove access with a harmless read.

```text
python3 ~/workspace/custom-connectors/custom.gemini/bin/gemini-api-run.py models list
```

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- Keep redirects disabled on authenticated requests.

- On a 401 or 403, check the request first. Confirm that the helper attached the credential, that the host is registered and that the placement and scopes match.

- Only when a request that carried the credential is still rejected, call `credentials.request_api_access` with the details above and `"reconnect": true`.

## List models

- List available models to check access and to pick a current model. This operation only reads data. Always list first and use only a listed model.

```text
python3 ~/workspace/custom-connectors/custom.gemini/bin/gemini-api-run.py models list
```

## Generate text

- Generate text from a prompt with a current model. This operation sends a prompt and returns model output.

```text
python3 ~/workspace/custom-connectors/custom.gemini/bin/gemini-api-run.py generate "Reply with the single word OK" --stream=false --output-format json
```

- With `--output-format json`, read the generated text from the `steps` entry of type `model_output`. Verified 2026-11-26: the wrapper route returned "OK" (default model `gemini-4-hydrogen`) and `models list` returned the live catalog. Use `-m MODEL` to select a specific listed model.

## Recover from errors

- A 404 for a model means the model is no longer available to that account. Try a newer listed model.

- A 401 or 403 means the credential, host or placement does not match. Check the helper output and the Connect details before reconnecting.

- After a failed or timed-out change, check the current state with a read before trying again, because the first request may have completed.

## Limits

- This connector does not reach NotebookLM. NotebookLM has no public API for a personal account, so NotebookLM work stays manual through its own interface.

- This connector does not provide a public API for Muse itself. Other agents cannot call Muse through this connector.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
