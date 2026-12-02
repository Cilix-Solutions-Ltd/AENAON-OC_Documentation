# Calling the SCTI API with an API key

*PolemAIrchOS developer guide · SCTI*

You will be provided an API key. It lets your scripts, pipelines and integrations read PolemAIrchOS threat reports, with the indicators extracted from them, and the news collected from threat intelligence feeds, and predict which threat actors are likely to exploit a vulnerability, all without a browser login. This guide shows you how to use it.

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
7. [Threat actor prediction](#threat-actor-prediction)
8. [Keeping your key safe](#keeping-your-key-safe)
9. [TAXII feeds](#taxii-feeds)
10. [Endpoint reference](#endpoint-reference)

## Quick start

1. **Receive your key.** You will be provided an API key that starts with `pak_`. Save it as soon as you receive it. PolemAIrchOS stores only a hash of the key and can't send it to you again, so if you lose it, ask your PolemAIrchOS contact for a replacement.

2. **Store it outside your code.** Keep it in an environment variable or your secret manager. The examples in this guide read it from `POLEMAIRCHOS_API_KEY`.

   ```bash
   export POLEMAIRCHOS_API_KEY='pak_…'
   ```

3. **Make a call.**

   ```bash
   curl -s -G https://polemairchos.com/api_v2/threat_analysis/recent \
     -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
     -d results_per_page=5
   ```

   A `200` response with JSON means the key works. For anything else, look up the status in [Errors](#errors).

## How your key works

A key looks like this: `pak_7Gm2xQvR9tLw•••••••••••••••••••••••••••••••`

| Part | Meaning |
|---|---|
| `pak_` | The type. Keys that start with `pak_` work on this API. |
| First 16 characters | Identify your key. Quote these, never the full key, when you ask about it. |
| 47 characters in total | PolemAIrchOS stores only a hash of the full key, so nobody can look it up or send it again. |

- **It is linked to an account and an organization.** The key belongs to the PolemAIrchOS account set up for you, and every request runs as that account. It is also issued for one organization, and calls that name an organization accept only that one.
- **It replaces a login.** No password or MFA prompt is involved, so anyone who has the key can use it as you. Treat it like a password.
- **It stops working when** the key is revoked or reaches its expiry date, or the account it belongs to loses access.
- **Its use is recorded.** PolemAIrchOS records when your key was last used, and can revoke it at any time.

## Making requests

- All paths in this guide are relative to `https://polemairchos.com/api_v2`. Use HTTPS.
- Send the key in the `Authorization` header: the word `Bearer`, one space, then the full key. Never put the key in a URL or query string, because URLs end up in logs and browser history.
- Responses are JSON, with timestamps in ISO 8601 and UTC. The exception is `/threat_analysis/download/{file_id}`, which returns a PDF. Save it with `curl -o`.
- `POST` requests take a JSON body. Send it with `Content-Type: application/json`.
- Lists take `page` (starting at 1) and a page size of at most 100. The page size is called `results_per_page`, except on `/feeds/news` and `/actors_prediction/history`, where it is `per_page`. It defaults to 50, or 20 on `/actors_prediction/history`. Lists return a `pagination` object with `page`, `per_page`, `total_items`, `total_pages`, `has_next` and `has_prev`. Keep asking for the next page while `has_next` is true.
- `/threat_analysis/extractions/{value}` isn't paged. It returns every matching report at once.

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
| 403 | `API key is not bound to this organization` | The `org_id` you sent isn't the organization your key was issued for. Send that organization's ID. See [Threat actor prediction](#threat-actor-prediction). |
| 403 | `Missing required permissions: …` | The account your key belongs to doesn't have the named permission in your organization, for example `actors_prediction.write`. Ask your PolemAIrchOS contact to grant it. |
| 422 | `{"code": 422, "errors": {"query": {"q": ["Missing data for required field."]}}}` | A parameter is missing or invalid. `errors` names the location (`query` or `json`) and the field to fix. |
| 400 | `{"message": "…"}` | The request was understood but can't be processed. The message says why. |
| 404 | `… not found` | The item doesn't exist. Check the ID or name in the path. |
| 429 | `Rate Limit Exceeded` | Wait for the seconds in `Retry-After`, then retry. See [Rate limits](#rate-limits). |
| 500 | `An unexpected error occurred. Please try again later.` | Something failed on the server. Retry later with a growing delay. If it keeps happening, send the endpoint and the time to your PolemAIrchOS contact. |

## Examples

These use the `POLEMAIRCHOS_API_KEY` environment variable from the quick start.

### Latest analysed reports

```bash
curl -s -G https://polemairchos.com/api_v2/threat_analysis/recent \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  -d results_per_page=10
```

Each item in `results` has the report's `id`, `title`, `url` (its source), `date_published` and `summary`, newest first.

### Search reports

```bash
curl -s -G https://polemairchos.com/api_v2/threat_analysis/search \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  --data-urlencode 'q=ransomware healthcare' \
  -d results_per_page=20
```

`q` is plain text. A report matches when it contains every word, in any order, and related word forms match too, so `exploit` also finds *exploited*. Results come best match first, and each one has a `rank`: higher means a better match.

### One report and its indicators

```bash
curl -s https://polemairchos.com/api_v2/threat_analysis/file/$REPORT_ID \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY"
```

`result` holds the report's `summary` and `description`, its STIX bundle in `stix_file`, and `extractions`: the indicators found in it, grouped by category (IP addresses, domains, hashes, CVE IDs and so on). Each indicator has a `value`.

### Reports that mention an indicator

```bash
curl -s https://polemairchos.com/api_v2/threat_analysis/extractions/198.51.100.42 \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY"
```

The value must match exactly, as it appears in a report's extractions. You get every matching report at once, with the count in `num_results`. A value no report contains returns `404` `Extraction value not found`. Values that contain a slash, such as full URLs, can't be looked up this way.

### Download a report's PDF

```bash
curl -s -o report.pdf -w '%{http_code}\n' \
  https://polemairchos.com/api_v2/threat_analysis/download/$REPORT_ID \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY"
```

It prints the status code. `200` means `report.pdf` holds the PDF. Only reports collected as PDF files have one: for any other report you get `404`, and the file holds the JSON error instead.

### Latest news

```bash
curl -s -G https://polemairchos.com/api_v2/feeds/news \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  -d per_page=20
```

Articles come back in `news`, newest first. Add `sort_order=asc` for oldest first. Each has an `id`, `title`, `url`, `date_published` and `summary`. To find articles by name instead, `/feeds/search` returns those whose title or URL contains `q`, ignoring case.

### A small Python client

Uses `requests`. It waits out rate limits, raises on any other error, pages through search results and then reads the indicators of the best matches.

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


# Find every report about ransomware, across all result pages.
reports, page = [], 1
while True:
    params = {"q": "ransomware", "page": page, "results_per_page": 100}
    data = call("GET", "/threat_analysis/search", params=params)
    reports.extend(data["results"])
    if not data["pagination"]["has_next"]:
        break
    page += 1

# Print the indicators found in the ten best matches.
for report in reports[:10]:
    detail = call("GET", f"/threat_analysis/file/{report['id']}")["result"]
    print(report["title"] or report["url"])
    for category, indicators in detail["extractions"].items():
        print(f"  {category}: {', '.join(i['value'] for i in indicators[:5])}")
```

## Threat actor prediction

Threat actor prediction tells you which known threat actors are most likely to exploit a vulnerability. You give it a CVE from the PolemAIrchOS database, or describe the vulnerability in your own words. PolemAIrchOS extracts the attack methods involved and matches them against what is known about each actor.

Before you start, note these four points:

- **It works in the background.** Starting a prediction returns a `task_id` straight away. Ask for that task until its `status` is no longer `submitted`.
- **It belongs to your organization.** Every call takes your organization's ID as `org_id`, and must use the organization your key was issued for. If you didn't receive the ID with your key, ask your PolemAIrchOS contact. `GET /organizations` also lists the organizations your account belongs to, with their `id` and `name`.
- **It needs permissions.** The account your key belongs to needs `actors_prediction.read` in your organization to read predictions, and `actors_prediction.write` to start them.
- **It is not read-only.** Starting a prediction creates a task in your organization. Its members see the task in PolemAIrchOS and get a notification when it starts and when it ends.

The examples below also read your organization's ID from an environment variable:

```bash
export POLEMAIRCHOS_ORG_ID='your-organization-id'
```

### Start a prediction for a CVE

```bash
curl -s https://polemairchos.com/api_v2/actors_prediction/task \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"selectedOption\": \"database\", \"cve\": \"CVE-2024-3400\", \"org_id\": \"$POLEMAIRCHOS_ORG_ID\"}"
```

A `201` response returns `{"success": true, "message": "Actors prediction task created successfully", "task_id": 12345}`. Keep the `task_id`.

### Or describe the vulnerability yourself

```bash
curl -s https://polemairchos.com/api_v2/actors_prediction/task \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"selectedOption\": \"text\", \"description\": \"Unauthenticated remote code execution in a VPN gateway web portal\", \"org_id\": \"$POLEMAIRCHOS_ORG_ID\"}"
```

With `selectedOption` set to `text`, `description` is required. `cve` is optional and only labels the task; without it the task's `cve_name` is `Unknown`.

### Get the result

```bash
curl -s -G https://polemairchos.com/api_v2/actors_prediction/task/$TASK_ID \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  -d org_id=$POLEMAIRCHOS_ORG_ID
```

The response has the task's `task_id`, `cve_name`, `description`, `status`, `custom_cve` (`true` for a description you wrote), `date_added`, `methods` and `results`.

`status` is `submitted` while the prediction runs. It then becomes `finished` or `failed`. Ask again every 30 seconds or so until it changes. `methods` lists the attack methods extracted from the vulnerability.

`results` is `null` while the task runs and when it fails. Once the task finishes it holds these fields:

| Field | What it holds |
|---|---|
| `total_matches` | The matching actors. Each match has `APT` (the actor's name), `Score` (confidence from 0 to 1), `Method` (the number of the analysis method that found it) and `Usage` (how the actor uses the technique). |
| `histogram` | Matches per actor, as two lists in the same order: `actors` and `counts`. |
| `matches_counter` | Matches per analysis method, as two lists in the same order: `id` (the methods) and `matches` (their counts). |
| `summary` | A written analysis of the vulnerability and the relevant actors, formatted as HTML. |

If `results` is `null` on a finished task, or `total_matches` is empty, no actor matched.

### List past predictions

```bash
curl -s -G https://polemairchos.com/api_v2/actors_prediction/history \
  -H "Authorization: Bearer $POLEMAIRCHOS_API_KEY" \
  -d org_id=$POLEMAIRCHOS_ORG_ID -d status=finished -d per_page=50
```

This returns your organization's predictions, newest first. They are in `tasks`, and each has `task_id`, `cve_name`, `status`, `date_added`, `methods_count`, `matches_count` and `custom_cve`. These filters are optional:

- `status`: `submitted`, `finished` or `failed`.
- `custom_cve`: `true` or `false`.
- `search`: matches part of the CVE name or description.
- `date_from` and `date_to`: dates as `YYYY-MM-DD`.

`sort_by` takes `date_added`, `cve_name`, `status`, `methods_count` or `matches_count`, and `sort_order` takes `asc` or `desc`. Sorting by `methods_count` or `matches_count` orders each page on its own, not the whole list.

### Errors specific to predictions

| Status | You see | What it means |
|---|---|---|
| 400 | `No CVE was given` | `selectedOption` is `database` but `cve` is missing. |
| 404 | `CVE not found` | PolemAIrchOS doesn't have that CVE. Check the ID, or describe the vulnerability with `selectedOption` set to `text`. |
| 400 | `Description can't be None: Nothing to extract from it.` | `selectedOption` is `text` but `description` is missing. |
| 404 | `Task not found` | No task with that ID exists in your organization. |
| 500 | `Failed to submit task for processing` | The prediction service couldn't take the task, and it is recorded as `failed`. Start a new one later. |

### In Python

This uses the `call` function from the Python client above.

```python
# Predict which threat actors may exploit a CVE, then wait for the result.
org_id = os.environ["POLEMAIRCHOS_ORG_ID"]
body = {"selectedOption": "database", "cve": "CVE-2024-3400", "org_id": org_id}
task_id = call("POST", "/actors_prediction/task", json=body)["task_id"]

while True:
    task = call("GET", f"/actors_prediction/task/{task_id}", params={"org_id": org_id})
    if task["status"] != "submitted":
        break
    time.sleep(30)

print(task["cve_name"], task["status"])
for match in (task["results"] or {}).get("total_matches") or []:
    print(f"  {match['APT']}: {round(match['Score'] * 100)}%  {match['Usage']}")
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

The 10 endpoints you can call with your key, grouped by data source. All of them are read-only except `POST /actors_prediction/task`, which starts a prediction. Paths are relative to the base URL.

### Threat reports (STIX) (5)

Reports and articles that PolemAIrchOS has analysed. Each has a summary, a STIX bundle and the indicators extracted from it, such as IP addresses, domains, file hashes and CVE IDs.

| Method | Path | What it does | Query parameters |
|---|---|---|---|
| GET | `/threat_analysis/recent` | List analysed reports, newest first | `page`, `results_per_page` |
| GET | `/threat_analysis/search` | Full-text search of analysed reports, best match first | `q` (required), `page`, `results_per_page` |
| GET | `/threat_analysis/file/{file_id}` | Get one report with its STIX bundle and extracted indicators | none |
| GET | `/threat_analysis/extractions/{value}` | List every report an indicator was extracted from | none |
| GET | `/threat_analysis/download/{file_id}` | Download the original PDF of a report collected as a PDF | none |

### Feeds and news (2)

Everything collected from the threat intelligence feeds, including articles that haven't been analysed yet. An article's `id` works with `/threat_analysis/file/{file_id}` once its analysis has finished.

| Method | Path | What it does | Query parameters |
|---|---|---|---|
| GET | `/feeds/news` | List news articles collected from the feeds | `page`, `per_page`, `sort_order` |
| GET | `/feeds/search` | Search feed items by URL and title | `q` (required), `page`, `results_per_page` |

### Threat actor prediction (3)

Predicts which threat actors are likely to exploit a vulnerability, from a CVE in the PolemAIrchOS database or from your own description. Predictions run in the background and belong to your organization. Reading them needs the `actors_prediction.read` permission and starting one needs `actors_prediction.write`. See [Threat actor prediction](#threat-actor-prediction).

| Method | Path | What it does | Parameters |
|---|---|---|---|
| POST | `/actors_prediction/task` | Start a prediction for a CVE or a description | JSON body: `selectedOption` (required, `database` or `text`), `org_id` (required), `cve`, `description` |
| GET | `/actors_prediction/task/{task_id}` | Get a prediction's status and results | `org_id` (required) |
| GET | `/actors_prediction/history` | List your organization's predictions, newest first | `org_id` (required), `page`, `per_page`, `status`, `custom_cve`, `search`, `date_from`, `date_to`, `sort_by`, `sort_order` |

---

*Describes the PolemAIrchOS backend API as of December 2026.*
