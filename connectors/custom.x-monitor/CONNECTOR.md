# X Monitor

- `custom.x-monitor` connects Muse to the X (Twitter) API v2 for read-only monitoring. It authenticates with the registered Bearer Token credential and calls only `api.x.com`.

- The X Developer account was registered on 2026-11-27 (project 「tudoi-x-monitor」, app 「tudoi-x-monitor-app」, free tier) under the X account @tudoijp. The Bearer Token was regenerated and registered the same night into this connector's own Secure Vault group, per the per-service credential-group design rule.

- The helper is `~/workspace/custom-connectors/custom.x-monitor/bin/x_api.py`. The token itself is never read, printed, or stored in any file: the runtime hands out a surrogate value, which the helper places in the Authorization header; the real token is swapped in only on an approved request to `api.x.com`.

## Operations (all read-only)

- `python3 x_api.py user <username>` — look up one user (e.g. `tudoijp`).
- `python3 x_api.py tweets <user_id>` — recent tweets of that user id.
- `python3 x_api.py tweet <tweet_id>` — one tweet by id, with author and referenced-tweet expansions.

No posting, liking, following, or deletion: the connector is read-only by design.

## Status

- Verification read attempted 2026-11-28: the request reached X but returned HTTP 402 "credits depleted". The free-tier account balance is zero, and reads require paid credits, so the API route is blocked until a credit purchase (a money decision, not made).
