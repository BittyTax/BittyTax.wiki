Although BittyTax is primarily targeted for UK tax rules and prices calculated in UK Pounds (GBP), the code has been designed to support other currencies and the possibility of adding tax rules for other countries.

The number of international users of BittyTax is growing, this page is used to describe those features.

## Config

To use the tools for a different local currency, you should change or add the following [config](https://github.com/BittyTax/BittyTax#config) in your bittytax.conf file.

```yaml
local_currency: 'EUR'
```

The default local currency is GBP if not specified.

See [BittyTaxAPI](https://github.com/BittyTax/BittyTax/wiki/BittyTaxAPI) for supported local currencies.

## Conversion Tool

The conversion tool `bittytax_conv` has full international support.

* Any fiat values derived from the exported data files are converted into the local currency
* The value headers in the output file indicate what currency has been used (i.e. "Buy Value in USD")

Note, for some desktop wallets (Electrum, QT Wallet, etc) we assume local time is 'Europe/London', this would better defined as [config](https://github.com/BittyTax/BittyTax#config). Someone please raise issue for this :) 
## Price Tool

The price tool `bittytax_price` has full international support.

```console
$ bittytax_price latest ETH
1 ETH=0.06787 BTC via CryptoCompare (Ethereum)
1 BTC=50,951.7517 EUR via CoinDesk (Bitcoin)
1 ETH=€3,458.10 EUR
```

## Accounting Tool

The accounting tool currently only supports tax rules for UK individuals and UK companies, but the initial 3 steps of processing are generic so support any local currency.

1. [Import Transaction Records](https://github.com/BittyTax/BittyTax#import-transaction-records)
1. [Audit Transaction Records](https://github.com/BittyTax/BittyTax#audit-transaction-records)
1. [Split Transaction Records](https://github.com/BittyTax/BittyTax#split-transaction-records)

**Note:** The bittytax tool does not validate that the `local_currency` matches the currency as specified in the header of the imported file. It is important that you check this is correct before processing your records.

You can use the `--export` option to retrieve your transaction records with the price data populated, if you wanted to do your taxes manually.

### FIFO

If you are interested in adding support for a countries tax rules, please fork the code and change any UK specific rules with your own countries requirements. Don't worry about making it compatible with the existing UK tax rules, I can do this once the common touch points have been discovered.

Lots of countries use the FIFO method (First In, First Out) to match buys with sells, you can use the `tax.match_sell(None)` method with no rule specified to achieve this.

## Related Issues

* [#40 USA?](https://github.com/BittyTax/BittyTax/issues/40)
* [#128 Add "Value Fiat" column to Transaction Records to indication which fiat Value fields are in](https://github.com/BittyTax/BittyTax/issues/128)
~                                                                                                                                                       