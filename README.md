# Btc-daily

A single-page dashboard showing how much Bitcoin settled on-chain in the last 24 hours, and how that compares with Visa's daily payment volume.

## What it shows

- **BTC moved:** estimated BTC sent in the last 24 hours
- **USD value:** that amount at the current BTC/USD price
- **Transactions** and **blocks** in the same window
- A bar comparing BTC's daily settlement value with Visa's (~$41B/day)

## Data sources

- [blockchain.info `/stats`](https://www.blockchain.com/explorer/api/blockchain_api): `estimated_btc_sent`, `n_tx`, `n_blocks_mined`
- [CoinGecko simple price](https://www.coingecko.com/en/api): BTC/USD

The data is fetched in the browser on page load and when you press **Refresh**. There's no build step and no backend.

## Running it

Open `btc-daily.html` in a browser, or serve the folder with any static host.

## Configuration

The Visa comparison figure is the `VISA_B` constant (billions of USD per day) near the top of the script. Change it there; the text, legend and bar all read from it.
