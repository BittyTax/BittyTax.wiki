# Overview
Binance has many different export formats, some provide better data accurately than others. Unfortunately there is not one report which covers everything.

| Data | Source | 
| --- | --- |
| Deposits (Crypto) | [Transaction History (Deposit History)](https://www.binance.com/en/my/wallet/history/deposit-crypto) |
| Withdrawals (Crypto) | [Transaction History (Withdrawal History)](https://www.binance.com/en/my/wallet/history/withdraw-crypto) |
| Deposits (Fiat) | [Transaction History (Deposit History)](https://www.binance.com/en/my/wallet/history/deposit-fiat) |
| Withdrawals (Fiat) | [Transaction History (Withdrawal History)](https://www.binance.com/en/my/wallet/history/withdraw-fiat) |
| Spot Trades | [Trade History](https://www.binance.com/en/my/orders/exchange/usertrade) |
| Conversions | [Convert History](https://www.binance.com/en/my/orders/convert/history) |
| Margin Trades | *Not supported* | 
| Distributions (Airdrops) | [Transaction History (Statements)](https://www.binance.com/en/my/wallet/history/all-crypto) |
| BNB conversions | [Transaction History (Statements)](https://www.binance.com/en/my/wallet/history/all-crypto) |
| Earning/Staking | [Transaction History (Statements)](https://www.binance.com/en/my/wallet/history/all-crypto) |
| Commissions (Referrals) | [Transaction History (Statements)](https://www.binance.com/en/my/wallet/history/all-crypto) |

## Deposits/Withdrawals
The transaction history for deposits/withdrawals can only be exported in 3 month ranges.

On the [Transaction History](https://www.binance.com/en/my/wallet/history) page, first select the 'Crypto' or 'Fiat' menu button.

Next, select 'Deposit' or 'Withdraw' from the Type dropdown menu. Finally click the "Export Deposit History", or "Export Withdrawal History" link.

Don't click the "Generate all statements" link, this is a different report format, see [Statements](#statements).

![BinanceCryptoDeposits](./images/BinanceCryptoDeposits.png)

You if have some overlaps in your exported transaction history, you can use the [duplicates option](https://github.com/BittyTax/BittyTax#duplicate-records) to filter these.

## Trade History (Spot Trades)
Binance only lets you download 6 months worth of trade history instantly.

From the [Trade History](https://www.binance.com/en/my/orders/exchange/usertrade) page click 'Export', then from the pop-up window, select the "Past 6 months" option, and click the 'Export' button.

![BinanceTradeExport](./images/BinanceTradeExport.png)

For data beyond 6 months, you have to request to generate a report (max 5 reports per month) which can take some time to produce, these reports can only contain 1 years worth of data. 

From the pop-up window, Select the "Beyond 6 months - Custom", and choose the date range you require, then click 'generate'.

When the report is ready, you can download it from the same location. The report will be available for 7 days.

![BinanceTradeStatement](./images/BinanceTradeStatement.png)

You if have some overlaps in your exported trade history, you can use the [duplicates option](https://github.com/BittyTax/BittyTax#duplicate-records) to filter these.

## Statements
The statements export format is not as accurate as others, for example, deposits/withdrawals do not include the transfer fee. Trades are split over multiple rows, making it difficult to reconstruct.

For this reason, the statements export should ideally only be used for data which cannot be obtained elsewhere, for example:

* Commissions for referrals
* Distributions (i.e. Airdrops)
* Earning/Staking
* BNB Conversion

If you cannot get all the different export files and only have statements exports, you can use the [binance_statements_only](https://github.com/BittyTax/BittyTax#binance_statements_only) config parameter. Setting this parameter to `True` will result in the statements exports being used for ALL transaction types.

On the [Transaction History](https://www.binance.com/en/my/wallet/history/all-crypto) page, click the "Generate all statements" link. Then from the pop-up window, select the required Range, and click 'Generate'. The Account and Coin options should be kept as default, which is 'All'.  Statements can only be exported in 3 month ranges.

Note: Not all distributions are Airdrops, some distributions are negative so instead will be represented as a Spend, it is important that you review these and recategorise them according.

When the report is ready, you can download it from the same location. The report will be available for 7 days.

![BinanceStatements](./images/BinanceStatements.png)

### BNB Convert
When converting dust (small balances) to BNB, do each token one at the time.

This makes life easier, so the parser can automatically turn these into trades. Otherwise the parser will leave the BNB Buy Quantities blank, as it doesn't know how to split the total BNB amount across the different converted tokens.

You will then have to populate these BNB amounts manually, using data from their [website](https://www.binance.com/en/my/wallet/history/bnbconvert). Beware the website only holds data for 3 months.

If the convert data is no longer available, you can use the [binance_multi_bnb_split_even](https://github.com/BittyTax/BittyTax#binance_multi_bnb_split_even) config parameter. Setting this parameter to `True` will instruct the [Conversion Tool](https://github.com/BittyTax/BittyTax#conversion-tool) to evenly split the BNB amount across each token converted.
