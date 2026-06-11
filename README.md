[Crypto Best Wallets Scraper](https://apify.com/piotrv1001/crypto-best-wallets-scraper?fpr=data)

## 🚀 Crypto Best Wallets Scraper

Monitor insider and whale wallet performance across several blockchains using data scraped from [gmgn.ai](https://gmgn.ai/).

## ✨ Features

- **Multi-Chain Support:**

- Solana (SOL)
- Ethereum (ETH)
- Base (BASE)
- Tron (TRON)
- **In-Depth Metrics:**

- Wallet address
- Profit & Loss (PnL)
- Realized gains
- Associated Twitter account
- Trade win rate
- KOL detection
- **Customizable Analysis:**

- Select analysis periods (7d or 30d)
- Receive structured JSON output for easy integration

## 📝 Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| chain | string | Yes | Target blockchain (`sol`, `eth`, `base`, `tron`) |
| period | string | Yes | Analysis duration (default is `7d`, alternative is `30d`) |

## 📊 Sample Output Data

The scraper provides structured JSON output with key wallet details. Example:

```
{
    "walletAddress": "ASxMiMb1AJGTU4AduPNB2CGqT1TiDqWkLvy7oCUnzw5x",
    "realizedProfit": 1192.8070254059944,
    "buy": 0,
    "sell": 3,
    "chain": "sol",
    "period": "7d",
    "realizedProfit30d": 1192.8070254059944,
    "realizedProfit7d": 1192.8070254059944,
    "realizedProfit1d": 1192.8070254059944,
    "pnl30d": 0.16426435089708138,
    "pnl7d": 113.62953042746427,
    "pnl1d": 113.62953042746427,
    "winrate": 100,
    "twitterUsername": "bebe6666666",
    "avatar": "https://pbs.twimg.com/profile_images/1411317496917815299/83vf3Uh9_normal.jpg",
    "tags": ["kol"]
}
```

Unlock valuable wallet insights with **Crypto Best Wallets Scraper** today! 🚀