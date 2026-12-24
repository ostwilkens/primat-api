# primat-api

Swedish grocery prices from Python: what each product costs today in each
store, from ICA, Coop, Willys, Hemköp, Lidl and City Gross.

This is the official client for the [Primat API](https://primat.nu/api). It
uses the standard library only and needs Python 3.10 or later.

```sh
pip install git+https://github.com/ostwilkens/primat-api
```

## What you can ask for

- **Prices per store**, read every day: the ordinary price, the member price,
  multibuy ("2 for 115 kr"), the campaign with its dates, and the price per
  kilo or litre.
- **Search** by name in the stores you choose, or in the whole country.
- **Barcodes**: every product that has a GTIN/EAN can be looked up by it, so
  the same product can be compared between chains.
- **Stores near a place** or a postcode, some 2,750 with current prices.
- **All current campaigns** in a store, or the whole price list.
- **Price history** since December 2025, on the Byrå plan.

The prices are those the stores show online. Lidl shows a national selection
of a few hundred products, mostly campaigns. For stores that sell nothing
online there are mostly campaign prices; each store says which with its
`tier`.

## A key

A key takes one call and is free:

```python
from primat_api import signup

key = signup("you@example.com")["api_key"]   # shown once: save it
```

It works at once, for seven days, with a small quota; `batch()` needs a
confirmed key. `Primat(key).confirm()` sends a mail to the address. Press
Bekräfta there and the key stays, on the free plan: 2,000 rows a day for
development, tests and simpler apps, with "Prisdata från primat.nu" and a link
shown next to the data. Apps in production use a paid plan; Basic can be tried
free for 30 days (card required): [plans and prices](https://primat.nu/data).

## Examples

What does it cost near me?

```python
from primat_api import Primat

api = Primat()                    # reads PRIMAT_API_KEY, or Primat(key)
stores = api.resolve("Uppsala")["default_selection"]    # the nearest of each chain
for row in api.products("zoegas presso", stores=stores)["data"]:
    print(row["chain"], row["name"], row["prices"]["regular"], row["prices"]["effective"])
```

Look up barcodes, with a confirmed key:

```python
answer = api.batch([{"gtin": "7310731101697"}], stores=stores)
for row in answer["data"][0]["results"]:
    print(row["chain"], row["store_id"], row["prices"])
```

One such row, from a Willys store in Uppsala on 23 December 2026, shortened:

```json
{"chain": "willys", "store_id": "2193", "gtin": "7310731101697",
 "name": "Presso Grovmald Mörkrost Presskaffe", "brand": "Zoégas", "package": "450 g",
 "prices": {"regular": 81.9, "member": 59.9, "effective": 59.9,
            "comparison": {"price": 182.0, "unit": "kg"},
            "offer": {"label": "59,90/st, Spara 22,00 kr/st, Max 2 köp"}}}
```

`regular` is what one costs today without a card. During a campaign it can be
the campaign's price: `offer["normal_price"]` then has the ordinary one.
`member` is what the chain's members pay. `effective` is the least one can pay
for each today, with the card and in multibuy: show it with what it takes.

Every current campaign in one store:

```python
for row in api.iter_prices("willys:2193", offers=True):
    print(row["name"], row["offer_price"], row["offer_valid_until"])
```

## Methods

| Method | What it gives |
| --- | --- |
| `signup(email, agent=None)` | a new key (a function, needs no key) |
| `confirm()` | sends the mail that turns a new key into one on the free plan |
| `me()` | your plan, its limits and what you have used today |
| `stores()` | the store register |
| `resolve(place)` | the stores near a place, a postcode or a position |
| `products(q, stores=, limit=)` | search |
| `product(chain, store_id, product_id)` | one product in one store |
| `prices(stores, offers=)`, `iter_prices(...)` | a store's whole price list, or its campaigns |
| `batch(lookups, stores=)` | up to 100 lookups by GTIN or product number |
| `deals(stores)` | ordinary prices that went down |
| `cheap(stores)` | products by price per kilo or litre |
| `history(...)`, `history_gtin(gtin)` | price history (Byrå) |

Each returns the API's JSON answer as a dict. An answer outside 2xx raises
`PrimatError` with `status`, `code` and `message`; the message says what to do.
When the API asks the client to wait up to a minute, it waits and tries again.

## For AI agents

Primat is also an MCP server, open and without login:

```sh
claude mcp add --transport http primat https://primat.nu/mcp
```

It compares products between stores near a place, lists offers and finds
stores: [primat.nu/koppling](https://primat.nu/koppling). An agent that signs
up for a key can say its name: `signup("you@example.com", agent="Claude Code")`.

## Terms

The code is MIT licensed. The data is not open data: you may build apps,
services and analyses on it, commercial ones too, but not resell it or pass it
on as a dataset, a mirror or a price API of your own
([terms, in Swedish](https://primat.nu/villkor)).

[Documentation](https://primat.nu/api) ·
[OpenAPI](https://primat.nu/api/v3/openapi.json) ·
[Source and examples](https://github.com/ostwilkens/primat-api) ·
[kontakt@primat.nu](mailto:kontakt@primat.nu)
