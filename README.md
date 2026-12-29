<p align="center">
  <a href="https://scrapfly.io/scrapers/booking"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Booking.com Scraper for Python. Hotels and guest reviews." width="100%">
  </picture></a>
</p>

# Booking.com Scraper for Python

Use `scrape_search` to find places to stay. For a specific hotel, use its URL with `scrape_hotel` for property details or `scrape_hotel_reviews` for guest feedback.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-bookingcom) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/bookingcom-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [bookingcom.py](bookingcom.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_hotel` | `url`, `checkin` | `price_n_days` |
| `scrape_hotel_reviews` | `url` | `max_pages` |
| `scrape_search` | `query` | `checkin`, `checkout`, `number_of_rooms`, `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"query": "QUERY", "max_pages": 1}'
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
      "basicPropertyData": {
        "type": "object",
        "properties": {
          "photos": {"type": "object"},
          "accommodationTypeId": {"type": "integer"},
          "externalReviewScore": {"type": ["object", "null"]},
          "__typename": {"type": "string"},
          "starRating": {"type": ["object", "null"]},
          "reviewScore": {"type": "object"},
          "ufi": {"type": "integer"},
          "id": {"type": "integer"},
          "isTestProperty": {"type": "boolean"},
          "paymentConfig": {"type": ["object", "null"]}
        }
      },
      "displayName": {
        "type": "object",
        "properties": {
          "text": {"type": "string"},
          "__typename": {"type": "string"},
          "translationTag": {"type": "object"}
        }
      },
      "location": {
        "type": "object",
        "properties": {
          "displayLocation": {"type": "string"},
          "__typename": {"type": "string"},
          "nearbyBeachNames": {"type": "array"}
        }
      },
      "priceDisplayInfoIrene": {
        "type": "object",
        "properties": {
          "__typename": {"type": "string"},
          "chargesInfo": {"type": "object"},
          "badges": {"type": "array", "items": {"type": "object"}},
          "excludedCharges": {"type": "object"},
          "rewards": {"type": "object"},
          "priceBeforeDiscount": {"type": "object"},
          "displayPrice": {"type": "object"},
          "taxExceptions": {"type": "array"},
          "discounts": {"type": "array", "items": {"type": "object"}},
          "useRoundedAmount": {"type": "boolean"}
        }
      },
      "mealPlanIncluded": {
        "type": ["object", "null"],
        "properties": {
          "mealPlanType": {"type": "string"},
          "text": {"type": "string"},
          "__typename": {"type": "string"}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_hotel</code> · url, title, description, address</summary>

```json
{
  "type": "object",
  "properties": {
    "url": {"type": "string"},
    "title": {"type": ["string", "null"]},
    "description": {"type": "string"},
    "address": {"type": ["string", "null"]},
    "images": {"type": "array", "items": {"type": "string"}},
    "lat": {"type": "string"},
    "lng": {"type": "string"},
    "price": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "available": {"type": "boolean"},
          "checkin": {"type": "string"},
          "minLengthOfStay": {"type": "integer"},
          "avgPriceFormatted": {"type": "string"}
        }
      }
    },
    "features": {"type": "object"}
  }
}
```

</details>

<details>
<summary><code>scrape_hotel_reviews</code> · reviewedDate, helpfulVotesCount, textDetails, guestDetails</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "reviewedDate": {"type": "integer"},
      "helpfulVotesCount": {"type": "integer"},
      "textDetails": {
        "type": "object",
        "properties": {
          "positiveText": {"type": ["string", "null"]},
          "negativeText": {"type": ["string", "null"]}
        }
      },
      "guestDetails": {"type": "object"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/bookingcom-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
