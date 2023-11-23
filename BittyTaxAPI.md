## Overview

The BittyTaxAPI is a free service for current and historical foreign exchange rates published by the [European Central Bank](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html). The reference rates are updated around 16:00 CET every working day.

BittyTaxAPI was created in response to the discontinuation of a free, and usable service, by both RatesAPI and [ExchangeRatesAPI](https://exchangeratesapi.io).

The rates returned by BittyTaxAPI are fully backwards compatible with those of RatesAPI and ExchangeRatesAPI, i.e. rounded to 10 decimal places.

This API may evolve to support other functions in the future.

## Uptime
You can check the uptime of the BittyTaxAPI server [here](https://stats.uptimerobot.com/N1rpVcNGMw).

## License
You are granted license to use this API server for personal use only. If you would like a license to use it for commercial purposes, please [get in touch](mailto:hello@bitty.tax).

## Support
If you have problems, either the API response, or connectivity, please raise an [issue](https://github.com/BittyTax/BittyTax/issues) on GitHub or contact via [Discord].

## API Endpoints

### Supported Symbols

Get a list of all the supported currencies.

#### API Request:

```console
https://api.bitty.tax/v1/symbols
```

#### API Response:
```
{
   "success":true,
   "symbols":{
      "AUD":"Australian Dollar",
      "BGN":"Bulgarian Lev",
      "BRL":"Brazilian Real",
      "CAD":"Canadian Dollar",
      [...]
   }
}
```

| Response | Description |
| --- | --- |
| success | True to false depending if API is successful or not. |
| symbols | All supported currencies with their respective three-letter currency codes and names. |

### Latest Rates 
Get the latest foreign exchange rates.

#### API Request:

```console
https://api.bitty.tax/v1/latest
    ? base = USD
    & symbols = GBP, EUR, CAD
```

| Parameter | Description |
| --- | --- |
| base | Currency code of your preferred base currency (default EUR). |
| symbols | List of comma-separated currency codes to limit output (default ALL symbols). |

#### API Response:

```
{
   "success":true,
   "base":"USD",
   "date":"2021-11-10",
   "rates":{
      "CAD":1.243381208,
      "EUR":0.865201592,
      "GBP":0.7401626579
   }
}
```

| Response | Description |
| --- | --- |
| success | True to false depending if API is successful or not. |
| base | Currency code of your preferred base currency (default EUR). |
| date | The date for which the latest rates are for. |
| rates | Exchange rate data for the currencies you have requested. |

### Historical Rates (Day)

Get historical rates for any day since 1999, date format must be YYYY-MM-DD.

#### API Request:

```console
https://api.bitty.tax/v1/2021-07-31
    ? base = USD
    & symbols = GBP, EUR, CAD
```

| Parameter | Description |
| --- | --- |
| base | Currency code of your preferred base currency (default EUR). |
| symbols | List of comma-separated currency codes to limit output (default ALL symbols). |

#### API Response:

```
{
   "success":true,
   "base":"USD",
   "date":"2021-07-30",
   "rates":{
      "CAD":1.243881928,
      "EUR":0.8409721638,
      "GBP":0.7160037003
   }
}
```

| Response | Description |
| --- | --- |
| success | True to false depending if API is successful or not. |
| base | Currency code of your preferred base currency (default EUR). |
| date | The date for which the historical rates are for. |
| rates | Exchange rate data for the currencies you have requested. |

### Historical Rates (Time Period)

Get historical daily rates for a time period of your choice, with a maximum of 31 days.

#### API Request:

```console
https://api.bitty.tax/v1/history
    ? start_at = 2022-01-03
    & end_at = 2022-01-04
    & base = USD
    & symbols = GBP, EUR, CAD
```

| Parameter | Description |
| --- | --- |
| start_at | The start date of your preferred time period. |
| end_at | The end date of your preferred time period. |
| base | Currency code of your preferred base currency (default EUR). |
| symbols | List of comma-separated currency codes to limit output (default ALL symbols). |

#### API Response:

```
{
   "success":true,
   "base":"USD",
   "rates":{
      "2022-01-03":{
         "CAD":1.269925143,
         "EUR":0.8806693087,
         "GBP":0.7409511229
      },
      "2022-01-04":{
         "CAD":1.275113042,
         "EUR":0.8866034223,
         "GBP":0.7413600496
      },
      "2022-01-05":{
         "CAD":1.272108844,
         "EUR":0.8834702712,
         "GBP":0.7381040728
      }
   }
}
```

| Response | Description |
| --- | --- |
| success | True to false depending if API is successful or not. |
| base | Currency code of your preferred base currency (default EUR). |
| rates | Exchange rate data for the dates and currencies you have requested. |

## Donations
If you would like to support the BittyTax project and the hosting of this API server, please consider [sponsoring](https://github.com/sponsors/BittyTax) us. You can also donate via [PayPal] or in [bitcoin]. All donations are gratefully received.

Disclosure: All donations go to Nano Nano Ltd, the creator and maintainer of this project. Nano Nano Ltd is not a charity, or non-profit organisation.

[Discord]: https://discord.gg/NHE3QFt
[PayPal]: https://www.paypal.com/donate?hosted_button_id=HVBQW8TBEHXLC
[bitcoin]: https://donate.bitty.tax
