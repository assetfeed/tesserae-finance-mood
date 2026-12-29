# finance_mood for Tesserae

A [Tesserae](https://github.com/dmellok/tesserae) widget that shows how much an asset is being talked about, and in what mood. Pick stocks, ETFs, crypto, forex or commodities and type up to four tickers. For each one the cell shows:

- the number of mentions on the latest day that has arrived,
- the AssetFeed Sentiment Index for that day, from 0 to 100,
- the last 7 days as bars.

It reports what people write about an asset, not market quotes, and it is not a trading signal. Days are not compared with each other, because stock mentions drop at weekends.

## What you need

The data comes from the [AssetFeed API](https://assetfeed.com/market-data/api), which we at AssetFeed run and maintain this widget for. It needs an API key. On the free AssetFeed plan, history covers 7 days.

Paste the key into the widget's "AssetFeed API key" setting, or set `ASSETFEED_API_KEY` in the environment Tesserae runs in.

## Install

Once the widget is listed in the community catalog: Settings → Widgets → Browse. To install by hand, copy this folder to `plugins/finance_mood` in your Tesserae directory and restart Tesserae.

## Good to know

- The figures are one value per UTC day and can be a couple of days behind, so the widget prints the date it is showing.
- A day with too few posts to score has no sentiment value and shows as "-", not as zero.
- The "History" option shows 7 days by default. 14, 30 and 90 days work only where your key includes them.
- Each ticker takes two requests, cached for a day, also when the dashboard is refreshed by hand. If the key is refused, does not include the chosen history or has no requests left, the widget says so.
- The free AssetFeed plan has a monthly usage limit, shared by everything on your account. Several tickers, together with your other use of the account, can run it out.
- The widget talks only to `api.assetfeed.com` and writes its cache to its own data directory.

## Tests

`python -m pytest tests` (the API replies are faked, no key is needed).

## License

AGPL-3.0-or-later. See [LICENSE](LICENSE).
