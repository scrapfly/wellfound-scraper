<p align="center">
  <a href="https://scrapfly.io/scrapers/wellfound"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Wellfound Scraper for Python. Startup and job listings." width="100%">
  </picture></a>
</p>

# Wellfound Scraper for Python

Give `scrape_search` a role to find openings. Use `scrape_companies` to read the company pages for selected employers.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-wellfound-aka-angellist) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/wellfound-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [wellfound.py](wellfound.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_companies` | `urls` | None |
| `scrape_search` | None | `role`, `location`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"role": "ROLE", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "__typename": {"type": "string"},
      "id": {"type": "string"},
      "companySize": {"type": ["string", "null"]},
      "highConcept": {"type": ["string", "null"]},
      "logoUrl": {"type": "string"},
      "name": {"type": "string"},
      "slug": {"type": "string"}
    }
  }
}
```

<details>
<summary><code>scrape_companies</code> · __typename, id, name, slug</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "__typename": {"type": "string"},
      "id": {"type": "string"},
      "name": {"type": "string"},
      "slug": {"type": "string"},
      "jobListingCounts": {
        "type": "object",
        "properties": {
          "__typename": {"type": "string"},
          "roles": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "__typename": {"type": "string"},
                "optionId": {"type": "string"},
                "name": {"type": "string"},
                "count": {"type": "integer"}
              }
            }
          },
          "locations": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "__typename": {"type": "string"},
                "optionId": {"type": "string"},
                "name": {"type": "string"},
                "count": {"type": "integer"}
              }
            }
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/wellfound-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
