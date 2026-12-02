# Calling the CTI API with an API key

*PolemAIrchOS developer guide · CTI*

You will be provided an API key. It lets your scripts, pipelines and integrations read PolemAIrchOS cyber threat intelligence without a browser login: CVEs, MITRE ATT&CK and FiGHT, the security databases and the Sigma and YARA detection rules. This guide shows you how to use it.

| | |
|---|---|
| **Base URL** | `https://polemairchos.com/api_v2` |
| **Header** | `Authorization: Bearer pak_…` |
| **Rate limit** | 200 requests / minute per key |
| **Responses** | JSON, timestamps in UTC |

## Contents

1. [Quick start](#quick-start)
2. [How your key works](#how-your-key-works)
3. [Making requests](#making-requests)
4. [Rate limits](#rate-limits)
5. [Errors](#errors)
6. [Examples](#examples)
7. [Keeping your key safe](#keeping-your-key-safe)
8. [TAXII feeds](#taxii-feeds)
9. [Endpoint reference](#endpoint-reference)

## Quick start

1. **Receive your key.** You will be provided an API key that starts with `pak_`. Save it as soon as you receive it. PolemAIrchOS stores only a hash of the key and can't send it to you again, so if you lose it, ask your PolemAIrchOS contact for a replacement.

2. **Store it outside your code.** Keep it in an environment variable or your secret manager. The examples in this guide read it from `POLEMAIRCHOS_API_KEY`.

   ```bash
   export POLEMAIRCHOS_API_KEY='pak_…'
   ```

3. **Make a call.**

   ```bash
   curl -s https://polemairchos.com/api_v2/cves/CVE-2024-3400 \
     -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY"
   ```

   A `200` response with JSON means the key works. For anything else, look up the status in [Errors](#errors).

## How your key works

A key looks like this: `pak_7Gm2xQvR9tLw•••••••••••••••••••••••••••••••`

| Part | Meaning |
|---|---|
| `pak_` | The type. Keys that start with `pak_` work on this API. |
| First 16 characters | Identify your key. Quote these, never the full key, when you ask about it. |
| 47 characters in total | PolemAIrchOS stores only a hash of the full key, so nobody can look it up or send it again. |

- **It is linked to an account.** The key belongs to the PolemAIrchOS account set up for you, and every request runs as that account.
- **It replaces a login.** No password or MFA prompt is involved, so anyone who has the key can use it as you. Treat it like a password.
- **It stops working when** the key is revoked or reaches its expiry date, or the account it belongs to loses access.
- **Its use is recorded.** PolemAIrchOS records when your key was last used, and can revoke it at any time.

## Making requests

- All paths in this guide are relative to `https://polemairchos.com/api_v2`. Use HTTPS.
- Send the key in the `Authorization` header: the word `Bearer`, one space, then the full key. Never put the key in a URL or query string, because URLs end up in logs and browser history.
- Responses are JSON, with timestamps in ISO 8601 and UTC. The exception is `/databases/entry/file`, which sends the file attached to a database entry, such as an exploit or a YARA or Sigma rule. Save it with `curl -o`.
- Lists take `page` (starting at 1) and a page size, usually `per_page` (at most 100). Most return a `pagination` object with `page`, `per_page`, `total_items`, `total_pages`, `has_next` and `has_prev`. Keep asking for the next page while `has_next` is true.

## Rate limits

Each key can make **200 requests per minute**. Keys used from the same network address may also share a limit of the same size. Responses carry these headers:

- `X-RateLimit-Limit`: the limit for the current window.
- `X-RateLimit-Remaining`: requests left in the window.
- `X-RateLimit-Reset`: when the window resets, as a Unix timestamp.
- `Retry-After`: seconds to wait. Act on it when you receive a 429.

Over the limit, the API returns `429` with `{"message": "Rate Limit Exceeded"}`. Wait for the `Retry-After` seconds, then retry. Retrying in a tight loop only keeps you limited.

## Errors

Error bodies are JSON with a `message` field, and sometimes `code` and `status` as well. A body with a `msg` field instead means the API did not recognize a `pak_` key in your request.

| Status | You see | What it means and what to do |
|---|---|---|
| 401 | `Invalid or expired API key` | The key is wrong, revoked or expired. Check for a copy-paste error. If that isn't it, ask your PolemAIrchOS contact for a new key. |
| 401 | `{"msg": "Missing Authorization Header"}` | No `Authorization` header reached the API. Add it, and call the `https://` URL directly, because some clients drop the header when they follow a redirect. |
| 422 | `{"msg": "Not enough segments"}` or another `msg` | The header doesn't hold a `pak_` key, so the API tried to read it as a login session. You also get this if you send a TAXII key. Send `Bearer`, a space and the full `pak_` key. |
| 403 | `API key owner is not an approved user` | The account your key belongs to is suspended or not yet approved. Contact your PolemAIrchOS contact. |
| 403 | `API key owner is no longer a member of the bound organization` | The account your key belongs to has lost its access. Contact your PolemAIrchOS contact. |
| 422 | `{"code": 422, "errors": {"query": {"q": ["Missing data for required field."]}}}` | A parameter is missing or invalid. `errors` names the location and the field to fix. |
| 400 | `{"message": "…"}` | The request was understood but can't be processed. The message says why. |
| 404 | `… not found` | The item doesn't exist. Check the ID or name in the path. |
| 429 | `Rate Limit Exceeded` | Wait for the seconds in `Retry-After`, then retry. See [Rate limits](#rate-limits). |
| 500 | `An unexpected error occurred. Please try again later.` | Something failed on the server. Retry later with a growing delay. If it keeps happening, send the endpoint and the time to your PolemAIrchOS contact. |

## Examples

These use the `POLEMAIRCHOS_API_KEY` environment variable from the quick start.

### Search CVEs

```bash
curl -s -G https://polemairchos.com/api_v2/cves/search \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  --data-urlencode 'q=buffer overflow cvss>7.0 vendor:microsoft product:windows' \
  -d per_page=20 -d sort_by=epss
```

By default `q` uses the advanced syntax, which accepts filters such as `cvss>7.0`, `vendor:`, `product:` and `version:`. Add `search_method=simple` for plain text. `sort_by` takes `cve_published`, `cve_modified`, `cvss_score`, `epss` or `name`. Each item in `results` has the CVE `name`, `description`, `cvss_score`, `epss` and `kev_flag`, among other fields.

### Search MITRE ATT&CK

```bash
curl -s -G https://polemairchos.com/api_v2/mitre/search \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  --data-urlencode 'q=credential dumping' \
  -d types=techniques -d domain=enterprise
```

Each result has a `type`, the MITRE `id` (such as `T1003`), a `name` and a `description`. `types` can be `tactics`, `techniques`, `groups`, `software`, `campaigns` or `mitigations`, and you can repeat it to search several. `domain` is `enterprise`, `mobile` or `ics`.

### A small Python client

Uses `requests`. It waits out rate limits, raises on any other error and pages through search results.

```python
import os
import time

import requests

BASE_URL = "https://polemairchos.com/api_v2"

session = requests.Session()
session.headers["Authorization"] = f"Bearer {os.environ['POLEMAIRCHOS_API_KEY']}"


def call(method, path, **kwargs):
    """Send one request, waiting out rate limits. Raises on any other error."""
    for _ in range(5):
        response = session.request(method, BASE_URL + path, timeout=60, **kwargs)
        if response.status_code == 429:
            time.sleep(int(response.headers.get("Retry-After", "10")))
            continue
        if not response.ok:
            try:
                body = response.json()
            except ValueError:
                body = {}
            reason = body.get("message") or body.get("msg") or response.text[:200]
            raise RuntimeError(f"{response.status_code}: {reason}")
        return response.json()
    raise RuntimeError("Still rate limited after 5 attempts")


# Collect every OpenSSL CVE scored above 9.0, across all result pages.
cves, page = [], 1
while True:
    params = {"q": "product:openssl cvss>9.0", "page": page, "per_page": 100}
    data = call("GET", "/cves/search", params=params)
    cves.extend(data["results"])
    if not data["pagination"]["has_next"]:
        break
    page += 1

for cve in cves:
    print(cve["name"], cve["cvss_score"], cve["epss"])
```

## Keeping your key safe

- **Keep it secret.** Don't commit it, paste it into tickets or chat, or put it in a URL. Load it from an environment variable or a secret manager.
- **Use a separate key for each integration.** Ask for one key per integration, so one can be revoked without breaking the others.
- **Know its expiry date.** Your key may expire. Ask your PolemAIrchOS contact when, and plan the switch before then.
- **Switch keys without downtime.** When you receive a replacement, deploy it, confirm your requests succeed, then ask for the old key to be revoked.
- **If your key leaks, report it at once** to your PolemAIrchOS contact so it can be revoked and replaced. Identify it by its first 16 characters.

## TAXII feeds

> If you also need STIX/TAXII 2.1 feeds, ask for a separate **TAXII key**, which starts with `taxii_`. TAXII keys work only at `https://polemairchos.com/taxii2/`, and `pak_` keys don't work there.

## Endpoint reference

The 46 endpoints you can call with your key, grouped by data source. All of them are read-only. Paths are relative to the base URL.

### CVEs (5)

| Method | Path | What it does |
|---|---|---|
| GET | `/cves/latest` | Get the latest CVEs, grouped by severity and recency |
| GET | `/cves/latest/{category}` | Get the latest CVEs in one category |
| GET | `/cves/search` | Search CVEs (advanced or simple query syntax) |
| GET | `/cves/stats` | Get CVE statistics for a date range and sources |
| GET | `/cves/{cve_name}` | Get one CVE from every available source |

### MITRE ATT&CK (15)

| Method | Path | What it does |
|---|---|---|
| GET | `/mitre/campaigns` | List all campaigns |
| GET | `/mitre/campaigns/{campaign_id}` | Get campaign details |
| GET | `/mitre/groups` | List all groups |
| GET | `/mitre/groups/{group_id}` | Get group details |
| GET | `/mitre/matrix` | Get ATT&CK matrix view |
| GET | `/mitre/mitigations` | List all mitigations |
| GET | `/mitre/mitigations/{mitigation_id}` | Get mitigation details |
| GET | `/mitre/search` | Global search across all MITRE entities |
| GET | `/mitre/software` | List all software (tools and malware) |
| GET | `/mitre/software/{software_id}` | Get software details |
| GET | `/mitre/stats` | Get statistics about MITRE ATT&CK data |
| GET | `/mitre/tactics` | List all tactics |
| GET | `/mitre/tactics/{tactic_id}` | Get tactic details |
| GET | `/mitre/techniques` | List all techniques |
| GET | `/mitre/techniques/{technique_id}` | Get technique details |

### MITRE FiGHT (5G) (19)

| Method | Path | What it does |
|---|---|---|
| GET | `/mitre/fight/addendums` | List all FiGHT addendums |
| GET | `/mitre/fight/addendums/{addendum_id}` | Get FiGHT addendum details |
| GET | `/mitre/fight/campaigns` | List all FiGHT campaigns |
| GET | `/mitre/fight/campaigns/{campaign_id}` | Get FiGHT campaign details |
| GET | `/mitre/fight/data-sources` | List all FiGHT data sources |
| GET | `/mitre/fight/data-sources/{data_source_id}` | Get FiGHT data source details |
| GET | `/mitre/fight/groups` | List all FiGHT groups |
| GET | `/mitre/fight/groups/{group_id}` | Get FiGHT group details |
| GET | `/mitre/fight/matrix` | Get FiGHT matrix view (tactics x techniques) |
| GET | `/mitre/fight/mitigations` | List all FiGHT mitigations |
| GET | `/mitre/fight/mitigations/{mitigation_id}` | Get FiGHT mitigation details |
| GET | `/mitre/fight/search` | Global search across all FiGHT entities |
| GET | `/mitre/fight/software` | List all FiGHT software |
| GET | `/mitre/fight/software/{software_id}` | Get FiGHT software details |
| GET | `/mitre/fight/stats` | Get statistics about FiGHT data |
| GET | `/mitre/fight/tactics` | List all FiGHT tactics |
| GET | `/mitre/fight/tactics/{tactic_id}` | Get FiGHT tactic details |
| GET | `/mitre/fight/techniques` | List all FiGHT techniques |
| GET | `/mitre/fight/techniques/{technique_id}` | Get FiGHT technique details |

### Security databases (4)

| Method | Path | What it does |
|---|---|---|
| GET | `/databases` | List the supported databases and their columns |
| GET | `/databases/entries` | List the entries of one database |
| GET | `/databases/entry` | Get everything about one entry |
| GET | `/databases/entry/file` | Download the file attached to an entry (exploits, YARA and Sigma rules, APT notes, annual reports) |

### Detection rules (Sigma and YARA) (3)

| Method | Path | What it does |
|---|---|---|
| GET | `/rules_tree/browse` | Browse the rule tree one level at a time |
| GET | `/rules_tree/rule/{rule_type}/{rule_id}` | Get full details for a single rule by type and UUID |
| GET | `/rules_tree/{node_id}/rules` | Get paginated rules assigned directly to a specific tree node, plus child subcategories with counts |

---

*Describes the PolemAIrchOS backend API as of November 2026.*
