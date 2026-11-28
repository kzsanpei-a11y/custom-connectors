# YouTube

- `custom.youtube` connects Muse to the YouTube Data API v3. It authenticates with the registered `api_key` credential as the `key` query parameter and calls only `www.googleapis.com`.

- The main use is the SA Reader YouTube modules (`sa_youtube.pr1`, `sa_ytchannel.pr1`, `sa_ytuploads.pr1`), run through `~/workspace/custom-connectors/custom.youtube/bin/youtube_sareader_run.py`. The runner deploys all .pr1 modules from `~/workspace/sareader-check/` into a temporary directory, replaces the `{APIKEY}` placeholder with the Secure Vault surrogate at run time, and deletes the directory when the run ends.

- The API key (display name 「API キー 2」) was created on 2026-11-28 in the existing Firebase project `tudoi-auth` (under kzsanpei@gmail.com), restricted to the YouTube Data API v3 only, and registered by 星野 the same night.

## Connect

- The connection was registered with `credentials.request_api_access` and these details. Reuse them to reconnect:

```json
{
  "provider": "youtube",
  "auth_scheme": "api_key",
  "placement": "query_param:key",
  "api_hosts": ["www.googleapis.com"]
}
```

- Before the first change in a conversation, prove access with a harmless read:

```text
python3 ~/workspace/custom-connectors/custom.youtube/bin/youtube_sareader_run.py sa_youtube q=点字
```

- If the registered value is ever wrong, the form shows as already added and cannot take a new value. Have the user disconnect YouTube once in the app settings, then issue a fresh registration link and have them paste the new value. Unlike some providers, a Google Cloud API key can be copied again from the console (Credentials → the key → show key), so a lost clipboard copy does not require rotation.

## Credentials

- The registered connection holds the credential. Helpers import `/opt/muse/skills/custom-connector-setup/bin/dynamic_credentials.py`, which returns an `hsurr:` surrogate and places it where the provider reads the key. Muse swaps in the real credential only on an approved request to a registered host.

- Never put a key, token, password or cookie in this doc, a helper, a command argument, an environment variable or a log. Never ask the user to paste one in chat.

- The registration page (agent.meta.ai) cannot be opened by an agent-driven browser; the user opens it from chat and pastes the key themselves. That is how the 2026-11-28 registration completed, after the browser-proxy paste route failed.

## Run the SA Reader YouTube modules

- The runner takes a module name and key=value parameters, and prints the sareader page as HTML:

```text
python3 ~/workspace/custom-connectors/custom.youtube/bin/youtube_sareader_run.py sa_youtube q=検索文字
python3 ~/workspace/custom-connectors/custom.youtube/bin/youtube_sareader_run.py sa_ytchannel id=UC...
python3 ~/workspace/custom-connectors/custom.youtube/bin/youtube_sareader_run.py sa_ytuploads playlistId=UU...
python3 ~/workspace/custom-connectors/custom.youtube/bin/youtube_sareader_run.py sa_youtube art=<videos.list URL>
```

- Verified on 2026-11-29: the search 「点字」 returned 「検索結果：約141118件」 with 50 results labelled by video title. (Result labels were the watch URLs in the first version; sareader.cgi was extended on 2026-11-29 with a `[ResultLink] Title` template so JSON responses can build labels from captures.)
- Navigation (layer 2, built 2026-11-29): a search result opens a video page (title, description) whose `[ArticleNav]` links lead to the channel module (`sa_ytchannel`) and from there to the channel's uploads list (`sa_ytuploads`, playlistItems). The full loop search → video → channel → uploads → video was verified live. Only `search.list` consumes the 100/day search bucket; the navigation calls use the standard bucket (1 unit each).
- The first verification attempt failed because the approval for the API call timed out unanswered; the retry succeeded after the user approved. An approval prompt for the googleapis call is expected behaviour, not an error.

## Limits

- `search.list` has its own quota bucket of 100 calls per day. One module search uses one call. The API is free within quota.
- One search or list shows at most 50 results: the API's `pageToken` paging cannot be carried by the current sareader.cgi, so the modules have no continuation yet. Supporting it needs a sareader.cgi extension.
- The connector is read-only. It cannot upload, edit, or manage a channel.

## Related skills

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
