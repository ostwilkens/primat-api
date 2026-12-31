# Primat API: Swedish grocery prices (svenska matpriser)

Daily grocery prices per store in Sweden, from ICA, Coop, Willys, Hemköp, Lidl
and City Gross: as an API with a free key, a Python package and an
[MCP server](https://github.com/ostwilkens/primat-mcp).
[In English below](#english).

Primat API är ett API för svenska matpriser: dagliga priser per butik från
ICA, Coop, Willys, Hemköp, Lidl och City Gross. Det här är Primats eget repo
för API:t, med OpenAPI-specifikationen, en liten Python-klient utan beroenden
och två exempel.

Dokumentation: [primat.nu/api](https://primat.nu/api) ·
Specifikation: [openapi.json](https://primat.nu/api/v3/openapi.json) ·
Nivåer och priser: [primat.nu/data](https://primat.nu/data) ·
Villkor: [primat.nu/villkor](https://primat.nu/villkor)

## Vad API:t innehåller

- Priserna som kedjorna själva publicerar per butik, insamlade varje dag.
- 2 758 butiker med aktuella priser och 153 030 produkter, enligt
  [primat.nu/press](https://primat.nu/press) den 23 december 2026. Aktuella
  siffror finns där.
- Varje butik har en täckningsnivå: `full` är hela sortimentet med priser,
  `offers_only` är kampanjpriser, där butiken inte listar hela sitt sortiment
  (för Lidl kedjans rikstäckande urval på nätet, några hundra varor, mest
  kampanjer).
- Varorna har GTIN/EAN, nyckeln för samma vara i olika butiker (null där
  kedjan inte publicerar någon).
- Prishistorik sedan december 2025. Historiken via API:t ingår i nivån
  Byrå, se [primat.nu/data](https://primat.nu/data).

### En prisrad

Varje vara i en butik bär prisfakta under `prices`:

| Fält | Betydelse |
| --- | --- |
| `regular` | Vad en kostar i dag utan medlemskort. Under en kampanj kan det vara kampanjens pris: det ordinarie står då i `offer.normal_price`. |
| `member` | Medlemspris, satt bara medan ett medlemspris gäller. |
| `multiprice`, `member_multiprice` | Styckpris vid köp av `quantity` stycken: `price` 7 med `quantity` 5 betyder "5 för 35 kr". |
| `comparison` | Jämförpris per kg, l, st eller m, räknat på ordinarie pris. |
| `offer` | Kampanjen bakom prissättningen just nu (pris, ordinarie pris, etikett, giltighetstid, medlemskrav), null när ingen gäller. `offer.member_only` är true när kedjan säger att kampanjen kräver dess medlemskort (till exempel ICA Stammis, Coop MedMera, Lidl Plus), false när kedjan inte säger det och null när vi inte vet. Utan kort är priset `regular`, eller `offer.normal_price` när `regular` är null. Är båda null har vi inget pris för den kunden. |
| `effective` | Det lägsta man kan betala för var och en just nu, med medlemskort och flerköp inräknade. Visa det tillsammans med vad det kräver, eller kombinera fälten själv när det ska vara exakt. |
| `previous` | Tidigare pris, i svaren från `/api/v3/deals`. |

Tidsstämplarna följer en ändringslogg: `changed_at` är den läsning som senast
ändrade varans pris eller förpackning i butiken, eller som fann den igen efter
ett uppehåll, och `confirmed_at` är när butiken senast kontrollerades. Ingen
ändring sedan `changed_at` betyder bekräftat oförändrat, inte omätt. En
kampanj som börjar eller slutar flyttar inte alltid `changed_at`: `offer` har
den som gäller nu. I historiken
står de dagar priset ändrades, och ett datum som saknas betyder oförändrat. Ett
`member_price` utan `price` betyder att kedjan bara publicerar medlemspriset,
och ett `effective` utan de andra två att bara kampanjens pris är känt, som för
många varor i butiker utan e-handel. Är alla tre null finns inget känt pris från
den dagen: varan har lämnat butiken, eller så är kampanjen slut.

Längre tillbaka än 95 dagar saknar historiken kampanjer hos Coop och ICA: alla i
butiker utan e-handel, och många i de övriga. Serien visar då varans pris utan
kampanjen, eller null där bara kampanjen var känd.

## Nyckel

Nyckeln skapas med ett anrop, utan mejlverifiering, och visas en gång i
svaret:

```sh
curl -X POST https://primat.nu/api/v3/signup \
  -H 'Content-Type: application/json' \
  -d '{"email": "du@exempel.se", "agent": "<din agent, frivilligt>"}'
```

`agent` är namnet på den AI-agent eller det verktyg som skapar nyckeln. Det är
frivilligt och visar oss vilka agenter som hittar API:t.

Nyckeln är provisorisk i 7 dagar, med en snäv kvot.
`POST /api/v3/confirm/request` skickar ett bekräftelsemejl. Länken i det öppnar
en sida där ägaren trycker Bekräfta, och då blir nyckeln en nyckel på
gratisnivån: 2 000 rader per dygn, för utveckling, test och enklare appar, med
synlig attribution där datat visas ("Prisdata från primat.nu" med länk till
primat.nu). Basic är nivån för appar i drift mot användare, och den kan du
prova gratis i 30 dagar (kort krävs). Nivåer och priser står på
[primat.nu/data](https://primat.nu/data).

Har kontot en betald nivå gäller den för de nycklar som kontots ägare har
skapat inloggad eller bekräftat. En nyckel från `signup` följer med nivån
när ägaren har loggat in på [primat.nu/konto](https://primat.nu/konto) och
tryckt Aktivera på den.

Nyckeln skickas som `Authorization: Bearer <nyckel>` eller
`X-API-Key: <nyckel>`. Hemliga nycklar (`primat_live_…`) används på servern.
Publika nycklar (`primat_pk_…`) är gjorda för webbappar: de kan bara läsa,
svarar bara när anropet anger en av dina domäner som origin och använder
kontots rader per dag, högst 1 000 000 rader per dag genom kontots publika
nycklar tillsammans. Nycklarna hanteras på
[primat.nu/konto](https://primat.nu/konto).

## Snabbstart med curl

```sh
export PRIMAT_API_KEY='<din nyckel>'

# Butikerna vid en ort, med sajtens eget standardval:
curl -H "Authorization: Bearer $PRIMAT_API_KEY" \
  'https://primat.nu/api/v3/stores/resolve?place=Uppsala'

# En sökning i två av butikerna:
curl -H "Authorization: Bearer $PRIMAT_API_KEY" \
  'https://primat.nu/api/v3/products?q=banan&stores=willys:2193,hemkop:4256&limit=5'
```

`default_selection` i svaret från `stores/resolve` är en lista med
`chain:store_id`, klar att använda som `stores=`. Hela sortiment hämtas från
`/api/v3/prices`, i sidor som följs med `next_cursor` tills den är null. Med
`offers=1` ger samma anrop bara raderna där `offer_price` är satt: butikernas
aktuella kampanjer, medlemskampanjerna inräknade, utan resten av sortimentet.
`offer_member_only` på raden säger om kampanjen kräver medlemskap.

```sh
# Bara kampanjerna i en butik:
curl -H "Authorization: Bearer $PRIMAT_API_KEY" \
  'https://primat.nu/api/v3/prices?stores=willys:2193&offers=1'
```

Varje rad bär varans kategori i `category`: kedjans egen kategoriväg med
kedjans egna namn och huvudkategorin först, till exempel
`Kött, chark & fågel > Kött > Fläsk`. Samma värde står på varuraderna i
`/api/v3/products`. Varje kedja har sitt eget träd, och `category` är null
när kedjan inte anger någon kategori.

```sh
# De tio bästa erbjudandena i två butiker:
curl -H "Authorization: Bearer $PRIMAT_API_KEY" \
  'https://primat.nu/api/v3/deals?stores=willys:2193,hemkop:4256&offers=1&limit=10'
```

`/api/v3/deals` med `offers=1` ger butikernas kampanjer med störst sänkning på
mat först, en rad per kampanj. Utan `stores=` får du kampanjerna som en hel
kedja har. Utan `offers=1` ger det sänkta ordinarie priser med tidigare pris,
på varor utan kampanj. `/api/v3/cheap` ger varorna med lägst jämförpris. Alla
anrop: [primat.nu/api](https://primat.nu/api).

Ett svar som inte är 2xx har formen `{"error": {"code", "message"}}`, med
`Retry-After` eller `WWW-Authenticate` när det är relevant. Felkoderna står i
[specifikationen](https://primat.nu/api/v3/openapi.json).

## Python

```sh
pip install primat-api
```

Paketet är en enda fil, `primat_api.py`. Den använder bara standardbiblioteket
och kräver Python 3.10 eller senare. Det går lika bra att kopiera filen.

```python
from primat_api import Primat

api = Primat()  # nyckeln läses från PRIMAT_API_KEY

place = api.resolve(place="Uppsala")
stores = place["default_selection"]

for row in api.products("mellanmjölk", stores=stores, limit=20)["data"]:
    prices = row["prices"]
    print(row["chain"], row["store_id"], row["name"],
          prices["regular"], prices["effective"])

# En butiks aktuella kampanjer, med varans kategori:
for row in api.iter_prices("willys:2193", offers=True):
    print(row["category"], row["name"], row["offer_price"],
          row["offer_label"], row["offer_valid_until"],
          "medlem" if row["offer_member_only"] else "")
```

Hela prislistan för samma butik är omkring 11 000 rader, fler än en
gratisnyckel har på en dag (*about 11,000 rows, more than a free key has in a
day*):

```python
for row in api.iter_prices("willys:2193", limit=500):
    print(row["product_id"], row["name"], row["price"])
```

| Metod | Anrop |
| --- | --- |
| `signup(email, agent=)`, en funktion utan nyckel | `POST /api/v3/signup` |
| `confirm()` | `POST /api/v3/confirm/request` |
| `me()` | `GET /api/v3/me` |
| `stores(all=False)` | `GET /api/v3/stores` |
| `resolve(place, postcode=, lat=, lon=)` | `GET /api/v3/stores/resolve` |
| `products(q, stores=, limit=)` | `GET /api/v3/products` |
| `product(chain, store_id, product_id)` | `GET /api/v3/products/{chain}/{store_id}/{product_id}` |
| `prices(stores, cursor=, limit=, offers=)`, `iter_prices(stores, limit=, offers=)` | `GET /api/v3/prices` |
| `deals(stores, limit=, lookback_days=)` | `GET /api/v3/deals` |
| `cheap(stores, limit=)` | `GET /api/v3/cheap` |
| `batch(lookups, stores=)` | `POST /api/v3/batch` |
| `history(chain, store_id, product_id)`, `history_gtin(gtin, stores=)` | `GET /api/v3/history/...` |

Varje metod returnerar API:ets JSON-svar som en dict. Ett svar som inte är
2xx blir ett `PrimatError` med `status`, `code`, `message`, `details` och
`retry_after`. Underklasserna är `AuthenticationError` (401),
`PaymentRequiredError` (402: `trial_required`, `tryout_expired`,
`tryout_used`), `PermissionDeniedError` (403, till exempel
`upgrade_required`), `NotFoundError` (404) och `RateLimitError` (429). Vid
429 `rate_limited` och vid 503 väntar klienten den tid som `Retry-After`
anger, om den är högst en minut, och försöker sedan igen, högst två gånger.

Exempel i [examples/](examples):

```sh
export PRIMAT_API_KEY='<din nyckel>'
python3 examples/compare_nearby.py Uppsala "mellanmjölk eko"   # en vara i butikerna vid en ort
python3 examples/store_deals.py Uppsala                        # prissänkningar i en butik
```

Specifikationen i [openapi.json](openapi.json) är en kopia av
https://primat.nu/api/v3/openapi.json och uppdateras med
`python3 scripts/update_openapi.py`.

## MCP-server

Claude, ChatGPT, Codex och andra MCP-klienter kan läsa priserna utan nyckel:
jämföra en vara mellan butikerna nära en ort, lista erbjudanden och hitta
butiker.

```sh
claude mcp add --transport http primat https://primat.nu/mcp
```

Mer: [primat.nu/koppling](https://primat.nu/koppling).

## Din egen databas

Med Pro har du alla aktuella priser i en egen databas, i SQLite, DuckDB
eller Postgres, eller som Parquet-filer direkt från flödet. Du hämtar en
ögonblicksbild en gång och sedan bara ändringarna, som kommer efter varje
prisvåg (de flesta mellan midnatt och nio på morgonen). Databasen ingår i
Pro och Byrå.

```sh
export PRIMAT_API_KEY='<din nyckel>'
uv run https://primat.nu/api/synk/primat-sync.py sqlite:///primat.sqlite
```

Kör samma kommando regelbundet, till exempel varje timme med cron, så hålls
databasen aktuell: en körning hämtar bara det som ändrats sedan förra
körningen. Med `--watch` går klienten hela tiden. Hur flödet fungerar:
[primat.nu/api#synk](https://primat.nu/api#synk).

## Villkor och licens

Koden i det här repot är MIT-licensierad, se [LICENSE](LICENSE).

Datat är inte öppen data. Det som API:t och databasen levererar regleras av
villkoren på [primat.nu/villkor](https://primat.nu/villkor). Där står bland
annat:

- Appar, tjänster och analyser får byggas på datat, även kommersiellt.
- Program hämtar data via API:t, inte genom att läsa sidorna på primat.nu.
- Datat får inte återförsäljas, vidaredistribueras eller tillgängliggöras som
  dataset, spegel eller eget prisdata-API, oavsett nivå.
- Den egna databasen är för ditt eget bruk.

Primat är under utveckling. Strukturen, datat och prismodellen kan ändras,
och då meddelas användarna via e-post.

Frågor: [kontakt@primat.nu](mailto:kontakt@primat.nu).

---

## English

The Primat API serves daily per-store Swedish grocery prices from ICA, Coop,
Willys, Hemköp, Lidl and City Gross: regular, member, multibuy and campaign
prices, GTIN/EAN-keyed. The API also has price history since December 2025,
on the Byrå plan. Further back than 95 days the history lacks campaigns at Coop
and ICA: all of them at stores without e-commerce, many at the others. This is
Primat's own repository for the API: the OpenAPI spec, a small dependency-free
Python client and two examples.

- [primat.nu/press](https://primat.nu/press) lists 2 758 stores with current
  prices (23 December 2026). Each store has a coverage tier: `full` (complete
  assortment with prices) or `offers_only` (campaign prices, no assortment;
  for Lidl, its national online selection of a few hundred products, mostly
  campaigns).
- Price facts under `prices`: `regular` (what one costs today without a card;
  during a campaign it can be the campaign's price, and `offer.normal_price`
  then has the ordinary one), `member`, `multiprice` and `member_multiprice`
  (per-unit price when buying `quantity`), `comparison` (unit price on the
  regular price), `offer` (the active campaign; its `member_only` is true when
  the chain says that it needs its loyalty card, false when it does not say so,
  null when we do not know), `effective` (the least one can pay for each right
  now, with the chain's card and in multibuy: show it with what it takes) and
  `previous` (on `/api/v3/deals`). Without the card the price is `regular`, or
  `offer.normal_price` when `regular` is null; when both are null we do not
  have that customer's price.
- `changed_at` is the last reading that changed the product's price or pack
  size in the store, or found it back after an absence; `confirmed_at` is when
  the store was last checked. No change since `changed_at` means confirmed
  unchanged, not unmeasured. A campaign that starts or ends does not always
  move it: `offer` has the one that runs now.

**Key.** A key in one call, no email round-trip:

```sh
curl -X POST https://primat.nu/api/v3/signup \
  -H 'Content-Type: application/json' \
  -d '{"email": "you@example.com", "agent": "<your agent, optional>"}'
```

`agent` is the name of the AI agent or tool that signs up. It is optional and
tells us which agents find the API.

The key is provisional (7-day TTL, tight quota). The confirmation mail
(`POST /api/v3/confirm/request`) links to a page where the owner presses
Bekräfta, which upgrades the key to the free tier: 2,000 rows/day for
development, testing and simpler apps, with visible attribution where the data
is shown ("Prisdata från primat.nu", linked to primat.nu). Basic is the plan
for apps in production, with a 30-day free trial (card required). Send the key
as `Authorization: Bearer <key>` or `X-API-Key: <key>`. Plans and prices:
[primat.nu/data](https://primat.nu/data).

A paid plan covers the keys its account's owner has created logged in or
confirmed. A key from `signup` runs on the plan once the owner has logged in
at [primat.nu/konto](https://primat.nu/konto) and pressed Aktivera on it.
Publishable keys (`primat_pk_…`, for web apps) use the account's rows per
day, at most 1,000,000 rows a day through the account's publishable keys
together.

**Quickstart.**

```sh
export PRIMAT_API_KEY='<your key>'
curl -H "Authorization: Bearer $PRIMAT_API_KEY" \
  'https://primat.nu/api/v3/stores/resolve?place=Uppsala'
curl -H "Authorization: Bearer $PRIMAT_API_KEY" \
  'https://primat.nu/api/v3/products?q=banan&stores=willys:2193,hemkop:4256&limit=5'
```

Full store catalogs come from `/api/v3/prices` as cursor pages: follow
`next_cursor` until it is null. With `offers=1` the same call returns only the
rows where `offer_price` is set: the stores' current campaigns, member
campaigns included (`offer_member_only` says which), without the rest of the
catalog
(`/api/v3/prices?stores=willys:2193&offers=1`). Every row carries the product's
`category`: the chain's own category path in the chain's own names, top level
first (`Kött, chark & fågel > Kött > Fläsk`), the same value as on the product
rows, and null when the chain states none.

`/api/v3/deals` with `offers=1` gives the stores' campaigns with the biggest
cuts on food first, one row for each
(`/api/v3/deals?stores=willys:2193,hemkop:4256&offers=1&limit=10`). Without
`stores=` it gives the campaigns that a whole chain has. Without `offers=1` it
gives drops of the ordinary price on products without a campaign.

**Python.** `pip install primat-api`, or
copy `primat_api.py`: one file, standard library only, Python 3.10+. See the
Python section above for the methods and the errors it raises (401, 402 with
`trial_required`, `tryout_expired` or `tryout_used`, 403, 404, 429 with
`Retry-After`). A key can be fetched from Python too:
`signup("you@example.com")["api_key"]`.

```python
from primat_api import Primat

api = Primat()  # reads PRIMAT_API_KEY
stores = api.resolve(place="Uppsala")["default_selection"]
for row in api.products("mellanmjölk", stores=stores, limit=20)["data"]:
    print(row["chain"], row["store_id"], row["name"], row["prices"]["regular"])
```

**MCP server.** Claude, ChatGPT, Codex and other MCP clients can read the
prices without a key: compare a product between the stores near a place, list
offers, find stores.

```sh
claude mcp add --transport http primat https://primat.nu/mcp
```

More: [primat.nu/koppling](https://primat.nu/koppling).

**Your own database.** Pro keeps all current prices in a database of your
own, in SQLite, DuckDB or Postgres, or as Parquet files straight from the
feed. You fetch a snapshot once and then only the changes, which arrive after
each price wave (most between midnight and 09:00 Swedish time). The database
is included in Pro and Byrå, and it is for your own use.

```sh
uv run https://primat.nu/api/synk/primat-sync.py sqlite:///primat.sqlite
```

**Terms.** The code in this repository is MIT licensed. The data is not open
data: its use is governed by [primat.nu/villkor](https://primat.nu/villkor)
(in Swedish). Apps, services and analyses built on the data are welcome,
commercial ones included. Programs fetch through the API, not by reading the
pages. The data may not be resold, redistributed or made available as a
dataset, mirror or price-data API of your own, on any plan. Primat is under
development: the structure, the data and the pricing model may change, and
users are told by email when they do.

Docs: [primat.nu/api](https://primat.nu/api) ·
Spec: [openapi.json](https://primat.nu/api/v3/openapi.json) ·
Plans and prices: [primat.nu/data](https://primat.nu/data) ·
Terms: [primat.nu/villkor](https://primat.nu/villkor) ·
Contact: [kontakt@primat.nu](mailto:kontakt@primat.nu)

More ways to get Swedish grocery prices, ours and others': [swedish-grocery-prices](https://github.com/ostwilkens/swedish-grocery-prices).
