# Musement Reviews Scraper: Python & JavaScript examples

Download reviews of Musement and TUI Musement activities as JSON, CSV or Excel, with the rating, the reviewer's country and the language version.

These examples use the [Musement Reviews Scraper](https://apify.com/knagymate/musement-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Musement.

## What you get

- Rating on a scale of 10 and the date of the review
- Review text, when there is one
- Country of the reviewer and locale of the review, for example `de-DE`
- Who they traveled with: alone, as a couple, with family or with friends, when it was given
- Five sort orders, from newest to lowest rating
- One Actor for musement.com and tuimusement.com

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 40 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Attractions and tour operators:** follow new visitor reviews of your own tickets and tours
- **Product managers at ticket sellers:** see what visitors complain about before you change a ticket, an entry slot or a meeting point
- **Competitor monitoring:** compare what visitors praise and criticise at similar attractions
- **Academic NLP and sentiment research:** collect review texts with ratings and dates as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "activityUrl": "https://www.musement.com/us/barcelona/sagrada-familia-entrance-tickets-330203/",
    "maxReviews": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/musement-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("date"), item.get("rating"), item.get("comment"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  activityUrl: "https://www.musement.com/us/barcelona/sagrada-familia-entrance-tickets-330203/",
  maxReviews: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/musement-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.date, item.rating, item.comment);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.15 |
| 1,000 reviews | $5.00 | $3.00 |
| 10,000 reviews | $50.00 | $30.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/musement-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Reviews since a date. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/musement-reviews-scraper) |
| Find complaints | Lowest ratings first, to see what goes wrong most often. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/musement-reviews-scraper) |
| Find what visitors praise | Highest ratings first, for the strong points of an attraction. | [best-reviews.json](examples/best-reviews.json) | [Run it](https://apify.com/knagymate/musement-reviews-scraper) |
| Reviews from TUI Musement | The same input works with a tuimusement.com page. | [tui-musement.json](examples/tui-musement.json) | [Run it](https://apify.com/knagymate/musement-reviews-scraper) |

## FAQ

**What are the limits?** One activity per run. The Actor returns 100 reviews by default; `maxReviews` changes that.

**Why do some reviews have no text?** Part of the visitors leave only a rating. These rows have a `rating` and an empty `comment`.

**Can I sort and set a date at the same time?** With `cutoffDate` the Actor always reads the newest reviews first, so `sortBy` is ignored.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Musement and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [Tiqets Reviews Scraper](https://apify.com/knagymate/tiqets-reviews-scraper): reviews of museums, attractions and guided tours on Tiqets, in 17 languages.
- [Headout Reviews Scraper](https://apify.com/knagymate/headout-reviews-scraper): customer reviews of tours, attractions and museum tickets on Headout.
- [Civitatis Reviews Scraper](https://apify.com/knagymate/civitatis-reviews-scraper): tour and activity reviews from Civitatis, with original and translated text.
- [Expedia Activities Reviews Scraper](https://apify.com/knagymate/expedia-activities-reviews-scraper): reviews of tours, attractions and day trips from Expedia Things To Do.
- [TUI Reviews Scraper](https://apify.com/knagymate/tui-reviews-scraper): hotel reviews from TUI, with category ratings, traveler type and recommendation rate.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
