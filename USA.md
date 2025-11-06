# USA
This feature branch supports IRS tax rules for US users [here](https://github.com/BittyTax/BittyTax/tree/features/usa-tax-rules).

It only has support for US, not UK. The plan is to merge this into the existing UK version, as well as adding support for potentially other countries at a later stage.

## Installation
Install via the ZIP archive:

```console
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/features/usa-tax-rules.zip 
```

Alternatively, if you have `git` installed, install using:

```console
pip install git+https://github.com/BittyTax/BittyTax@features/usa-tax-rules
```

Check the usa version has been installed successfully. It should show version v0.6.0.1.dev3.

```console
pip show BittyTax
bittytax --version
```

If you get problems you can try uninstalling first:

```console
pip uninstall BittyTax
```

## Config
The US version has/requires the config below which is different to the [defaults](https://github.com/BittyTax/BittyTax?tab=readme-ov-file#config) used by the UK version.

#### local_currency
The local currency should be set to USD.

```yaml
local_currency: 'USD'
```

#### local_timezone
The local timezone is used when calculating the tax year end, as well as the short-term/long-term holding period.  The local timezone defaults to US/Eastern. 

```yaml
local_timezone: 'America/New_York'
```

It is also important for the Conversion Tool, the following Wallets/Explorers export data with a local timestamp, this will be converted to UTC time.

* Electrum
* Qt Wallet 
* Trezor Suite
* Volt
* Zerion

Other US timezones can be configured:

| Region | Timezone Identifier |
| --- | ---|
| US/Alaska | 'America/Anchorage' |
| US/Aleutian | 'America/Adak' |
| US/Arizona | 'America/Phoenix' |
| US/Central | 'America/Chicago' |
| US/East-Indiana | 'America/Indiana/Indianapolis' |
| US/Eastern | 'America/New_York' (default) |
| US/Hawaii | 'Pacific/Honolulu' |
| US/Indiana-Starke | 'America/Indiana/Knox' |
| US/Michigan | 'America/Detroit' |
| US/Mountain | 'America/Denver' |
| US/Pacific | 'America/Los_Angeles' |

#### date_is_day_first
This parameter is used by the Conversion Tool when parsing dates which are in a localised format. For the US it needs to be set to `False`.

```yaml
date_is_day_first: False
```

It is used by the following parsers:

* Bitfinex
* CoinTracking
* Trezor Suite
* Volt

#### cost_tracking_method
This parameter controls the cost tracking method to be used.

* 0 = Universal - legacy method (default)
* 1 = Per-Wallet
* 2 = Per-Wallet (from 1 Jan 2025)

Universal is the default (if not configured). This legacy method keeps your asset costs in a single pool, ignoring which wallet it came from.

Per-Wallet tracks your costs per individual wallet. This requires all wallet transfers, a `Withdrawal` followed by a `Deposit`, to be defined correctly. BittyTax assumes transfers are happening in time sequence. If transfers are not correct it could result in a cost basis zero being used, see [cost_basis_zero_if_missing](#cost_basis_zero_if_missing).

Option 2. Is a combination of both methods for IRS compliance. For pre-2025, Universal tracking is used, and then from 1st Jan 2025 it's Per-Wallet.

#### universal_ordering
This parameter controls how transactions are ordered for the Universal cost tracking method.

* 0 = TID (default)
* 1 = Date - legacy ordering

Each transaction is allocated a unique Transaction ID (TID) to keep them time-ordered. If transactions have the exact same timestamp, then file ordering is maintained.

For Per-Wallet cost tracking, TID ordering is mandatory. This ensures that transfers between wallets happen in the correct sequence.

Date ordering is the legacy method. When transactions are ordered by date, the strict sequencing of transactions is not maintained. When an asset is bought/sold on the same day, the purchase could be happening after the disposal.

#### trade_allowable_cost_type
For US this should be set to 0, so the fee is attributed to only the buy asset for crypto-to-crypto trades. See [here](https://github.com/BittyTax/BittyTax?tab=readme-ov-file#trade_allowable_cost_type).

* 0 = Buy asset
* 1 = Sell asset
* 2 = Split evenly between the buy and sell asset

```yaml
trade_allowable_cost_type: 0
```

#### lost_buyback
Lost buyback is not required for the US. See [here](https://github.com/BittyTax/BittyTax?tab=readme-ov-file#lost_buyback).

```yaml
lost_buyback: False
```

#### fiat_income
Income received in fiat currency should be included along with crypto in the income report. See [here](https://github.com/BittyTax/BittyTax?tab=readme-ov-file#fiat_income).

```yaml
fiat_income: True
```

#### default_tax_rules
This parameter lets you set the default tax rules for the Accounting Tool. See [Tax Rules](#tax-rules) for options.

```yaml
default_tax_rules: 'US_INDIVIDUAL_FIFO'
```

#### cost_basis_zero_if_missing
When set to `True` BittyTax will automatically add an acquisition (Buy) with a cost basis of zero, for any disposal (Sell) amount where a matching Buy is missing from your transaction records. This applies to both Universal and Per-Wallet cost tracking methods.

When this happens the integrity check will fail since more tokens have been created than originally accounted for. The difference should be the total amount of the tokens created at zero cost.

The default for this parameter is `False`.

#### transaction_fee_allowable_cost
This parameter controls if transaction fees (the fee paid to miners for storing transactions on the blockchain) are an allowable cost or not.

For the US this is set to `False`, only trading fees are included as an allowed cost.

```yaml
transaction_fee_allowable_cost: False
```

## Accounting Tool
The table below summarises how each transaction type will be taxed according to the [IRS tax rules](https://www.irs.gov/individuals/international-taxpayers/frequently-asked-questions-on-virtual-currency-transactions).

| Transaction Type | Capital Gains | Income | 
| ---- | --- | --- |
| `Deposit` | | | 
| `Unstake` | | |
| `Mining` | | :white_check_mark: |
| `Staking-Reward` / `Staking` | | :white_check_mark: |
| `Interest` | | :white_check_mark: |
| `Dividend` | | :white_check_mark: |
| `Income` | | :white_check_mark: |
| `Gift-Received` |  | |
| `Fork` | | :white_check_mark: |
| `Airdrop` | | :white_check_mark: |
| `Referral` | | :white_check_mark: |
| `Cashback` | | :white_check_mark: |
| `Fee-Rebate` | | :white_check_mark: |
| `Trade` | :white_check_mark: | |
| `Swap` | :eight_spoked_asterisk: | |
| `Withdrawal` | | |
| `Stake` | | |
| `Spend` | :white_check_mark: | |
| `Gift-Sent` | :eight_spoked_asterisk: | | 
| `Gift-Spouse` | :eight_spoked_asterisk: | | 
| `Charity-Sent` | :eight_spoked_asterisk: | | 
| `Lost` | | |

:eight_spoked_asterisk: These are not liable for capital gains tax (within limitations), they will appear in the "Non-Taxable Transactions" section of your tax report.

Capital Gains disposals are categorised as either Short-Term or Long-Term depending on how long you have held the asset. Short-term means you have held the asset for less that 1 year.

You can see an example of the BittyTax US PDF report [here](https://github.com/BittyTax/BittyTax/blob/features/usa-tax-rules/data/BittyTax_Report_US.pdf).

### Cost Basis Method
The following cost basis methods are supported:

1. FIFO (First-In, First-Out)
2. LIFO (Last-In, First-Out)
3. HIFO (Highest-In, First-Out)
4. LOFO (Lowest-In, First-Out) 

All these methods are applied universally. It is not possible to change the cost basis method for an individual wallet.

If no matching acquisition can be found for a disposal, a warning will be produced and the Accounting Tool will exit with an error. That is unless the config parameter [cost_basis_zero_if_missing](#cost_basis_zero_if_missing) has been used.

### Tax Rules
The --taxrules command argument controls which cost basis method will be used. 

The following are supported for US.

1. US_INDIVIDUAL_FIFO 
2. US_INDIVIDUAL_LIFO
3. US_INDIVIDUAL_HIFO
4. US_INDIVIDUAL_LOFO

The default used, if this argument is not specified, is controlled by the config parameter [default_tax_rules](#default_tax_rules).

### Output Format
The command argument `--format` lets you choose the output format of your tax report.

The following options are available:

| Format | Description | Default Filename |
| --- | --- | --- |
| `PDF` | BittyTax tax report in PDF format (default) | BittyTax_Report.pdf |
| `EXCEL` | BittyTax tax report in Excel format | BittyTax_Report.xlsx |
| `IRS` | IRS Form 8949 PDF(s) | BittyTax_IRS-\<year\>.pdf |
| `TURBOTAX_CSV` | TurboTax Online "Other (Gain/Loss)" CSV format | BittyTax_TurboTax.csv |
| `TURBOTAX_TXF` | TurboTax Desktop TXF format | BittyTax_TurboTax.txf |
| `TAXACT` | TaxAct "1099-B CSV import" format | BittyTax_TaxAct.csv |

For example:
```console
bittytax BittyTax_Records.xlsx --format TURBOTAX_CSV
```

#### IRS
If you have more than 14 short or long-term disposals, multiple pages will be added to Form 8949 to accommodate them. Totals will only appear on the final page, not per page.

#### TurboTax
TurboTax may or may not recognise an acquisition date of "VARIOUS", i.e. when there are multiple purchase dates.

To help you categorise the disposal correctly, BittyTax will use "VARIOUS" in uppercase for a long-term disposal, and lowercase "various" for short-term.
