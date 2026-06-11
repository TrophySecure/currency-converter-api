[Currency Converter API](https://apify.com/gentle_cloud/currency-converter-api?fpr=data)

## 💱 What It Does

Converts currencies and fetches real-time exchange rates for **166 currencies** worldwide. Powered by the free ExchangeRate API — no API key required. Get instant conversions, full rate tables, and multi-currency comparisons.

## 📊 Modes

| Mode | Description | Output |
| --- | --- | --- |
| **Convert** | Convert a specific amount between currencies | Conversion results with rates |
| **All Rates** | Get all 166 exchange rates for a base currency | Complete rate table |
| **Multi-Base** | Compare rates across multiple base currencies | Cross-currency comparison |

## 🚀 How to Use

1. **Select a mode** — Choose your conversion or rate lookup type
2. **Set base currency** — Enter the source currency code (e.g., USD)
3. **Set targets** (optional) — Enter target currency codes, or leave empty for popular defaults
4. **Set amount** (optional) — Enter the amount to convert (default: 1000)
5. **Run the Actor** — Click "Start" and get results in seconds
6. **Download data** — Export as JSON, CSV, or Excel

### Input Examples

**Convert $1000 USD to specific currencies:**

```
{
    "mode": "convert",
    "base_currency": "USD",
    "target_currencies": "EUR,GBP,JPY,CNY,CAD",
    "amount": 1000
}
```

**Get all 166 rates for Euro:**

```
{
    "mode": "all_rates",
    "base_currency": "EUR"
}
```

**Compare USD, EUR, GBP against Asian currencies:**

```
{
    "mode": "multi_base",
    "base_currency": "USD,EUR,GBP",
    "target_currencies": "JPY,CNY,KRW,SGD,HKD,TWD,THB,INR",
    "amount": 100
}
```

## 📋 Sample Output

### Convert Mode

```
{
    "base_currency": "USD",
    "base_currency_name": "US Dollar",
    "target_currency": "EUR",
    "target_currency_name": "Euro",
    "exchange_rate": 0.867203,
    "amount": 1000,
    "converted_amount": 867.203,
    "rate_display": "1 USD = 0.867203 EUR",
    "conversion_display": "1000 USD = 867.203 EUR",
    "last_updated": "Wed, 18 Mar 2026 00:02:31 +0000",
    "fetched_at": "2026-03-18T12:00:00"
}
```

## 🌍 Supported Currencies (166 total)

### Major Currencies

| Code | Currency | Code | Currency |
| --- | --- | --- | --- |
| USD | US Dollar | EUR | Euro |
| GBP | British Pound | JPY | Japanese Yen |
| CNY | Chinese Yuan | CAD | Canadian Dollar |
| AUD | Australian Dollar | CHF | Swiss Franc |
| HKD | Hong Kong Dollar | SGD | Singapore Dollar |
| KRW | South Korean Won | INR | Indian Rupee |
| BRL | Brazilian Real | MXN | Mexican Peso |
| ZAR | South African Rand | SEK | Swedish Krona |
| TRY | Turkish Lira | AED | UAE Dirham |

Plus 148 more currencies including all major, minor, and exotic currency pairs.

## 📝 Notes

- **No API key required** — Uses the free ExchangeRate API
- **166 currencies** — Covers all major, minor, and exotic currencies
- **Daily updates** — Rates are updated once per day by the API
- **Fast execution** — Typically completes in 1-3 seconds
- **Rate precision** — Up to 6 decimal places for accurate calculations
- **ISO 4217 codes** — Uses standard three-letter currency codes