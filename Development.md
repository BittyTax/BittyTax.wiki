# Development

This page covers everything needed to set up a development environment, understand the codebase, and contribute code to BittyTax.

> **Before writing any code**, please read [CONTRIBUTING.md](https://github.com/BittyTax/BittyTax/blob/master/CONTRIBUTING.md) — all PRs must have a linked issue.

---

## Contents

- [Development Environment](#development-environment)
- [VS Code Setup](#vs-code-setup)
- [PyCharm Setup](#pycharm-setup)
- [Running Tools as Modules](#running-tools-as-modules)
- [Code Style and CI Checks](#code-style-and-ci-checks)
- [Parser Architecture](#parser-architecture)
  - [DataParser Registration](#dataparser-registration)
  - [DataParser Constructor](#dataparser-constructor)
  - [row_handler vs all_handler](#row_handler-vs-all_handler)
  - [Dynamic Header Matching](#dynamic-header-matching)
  - [Multiple Parsers per File](#multiple-parsers-per-file)
  - [Backward Compatibility](#backward-compatibility)
  - [The deprecated Parameter](#the-deprecated-parameter)
  - [DataRow Fields](#datarow-fields)
  - [TransactionOutRecord Fields](#transactionoutrecord-fields)
  - [TrType — Transaction Types](#trtype--transaction-types)
  - [Error Handling in Parsers](#error-handling-in-parsers)
  - [Registering a New Parser](#registering-a-new-parser)
- [Merger Architecture](#merger-architecture)
- [Debug Mode](#debug-mode)
- [Writing Tests](#writing-tests)

---

## Development Environment

Clone the repository and install the package in editable mode with all development dependencies:

```
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/master.zip#subdirectory=src/svglib
pip install -e ".[dev]"
```

The `svglib` line installs a spoof package that satisfies the dependency without pulling in the full `svglib` library. This must be installed **before** `.[dev]`.

The `.[dev]` extras install: `black`, `isort`, `flake8`, `pylint`, `pyenchant`, `djlint`, `mypy`, `pytest`.

---

## VS Code Setup

The repository includes pre-configured launch and settings files in `.vscode/`.

**Recommended extensions:** The repository includes a `.vscode/extensions.json` file with recommended extensions. VS Code will prompt you to install them when you open the workspace. Alternatively install them manually: `ms-python.python`, `ms-python.black-formatter`, `ms-python.isort`, `ms-python.mypy-type-checker`, `ms-python.pylint`, `ms-python.flake8`, `monosans.djlint`.

**Required extension:** Install [Command Variable](https://marketplace.visualstudio.com/items?itemName=rioj7.command-variable) (`rioj7.command-variable`) — this powers the file picker dialogs used by the debug configurations.

Five debug configurations are provided in `.vscode/launch.json`:

| Configuration | Tool | Notes |
|---|---|---|
| `bittytax_conv` | Conversion tool | Prompts for one or more input files and output format |
| `bittytax` | Accounting tool | Prompts for a transaction records file (defaults to `data/example.xlsx`) |
| `bittytax_price list` | Price tool | Lists available assets |
| `bittytax_price latest` | Price tool | Prompts for asset, quantity and data source |
| `bittytax_price historic` | Price tool | Prompts for asset, date, quantity and data source |

All configurations run with `--debug` enabled automatically.

---

## PyCharm Setup

The repository includes pre-configured shared run configurations in the `.run/` directory. PyCharm will pick these up automatically:

| Configuration | Module |
|---|---|
| `bittytax` | `bittytax.bittytax` |
| `bittytax_conv` | `bittytax.conv.bittytax_conv` |
| `bittytax_price` | `bittytax.price.bittytax_price` |

All configurations run with `--debug` enabled. Use `$FilePrompt$` to select input files at runtime.

---

## Running Tools as Modules

If the package is not installed via `pip`, the tools can be run directly as Python modules from the repository root:

```
python -m bittytax.conv.bittytax_conv [args]
python -m bittytax.bittytax [args]
python -m bittytax.price.bittytax_price [args]
```

---

## Code Style and CI Checks

CI runs automatically on every push and pull request. All checks must pass before a PR can be merged. Run the following from the repository root before submitting:

```
isort .
black .
flake8 .
pylint .
mypy . --install-types --non-interactive
pytest -q --maxfail=1 tests
```

> **Note:** `djlint .` is only required if you have modified the Jinja HTML templates in `src/bittytax/templates/`.

**Spell check** (runs as a separate CI job):

```
pylint --spelling-dict=en_GB .
```

Platform notes for the spell checker:

- **Windows**: works out of the box — `pyenchant` bundles `libenchant`.
- **macOS**: install `enchant` first: `brew install enchant`
- **Linux**: install system packages first: `sudo apt-get install libenchant-2-dev aspell-en`

If a new crypto or technical term triggers the spell checker, add it to `.pylint_dictionary` rather than suppressing the warning.

**Line length** is 100 characters (`black` and `flake8` are both configured for this).

**Python 3.7+ compatibility** must be maintained. Do not use language features introduced after Python 3.7 (walrus operator `:=`, `match` statements, f-string `=` specifier, etc.). Note: CI tests against Python 3.10–3.14.

---

## Parser Architecture

Parsers are located in `src/bittytax/conv/parsers/`. Each parser file defines one or more `DataParser` objects and their handler functions.

### DataParser Registration

Registration is **implicit** — a `DataParser` instance registers itself in `DataParser.parsers` (a class-level list) during `__init__`. Simply instantiating a `DataParser` at module level is sufficient to register it.

Parsers are discovered by `src/bittytax/conv/parsers/__init__.py`, which imports every parser module. When adding a new parser file, it **must** be imported there.

### DataParser Constructor

```python
DataParser(
    p_type=ParserType.EXCHANGE,   # WALLET | EXCHANGE | SAVINGS | EXPLORER | ACCOUNTING | SHARES | GENERIC
    name="My Exchange",           # Display name
    header=["Date", "Type", ...], # Column headers; see Dynamic Header Matching below
    header_fixed=True,            # If False, extra columns beyond the header are allowed
    delimiter=",",                # Expected delimiter used for display
    worksheet_name=None,          # Excel worksheet name for all rows
    deprecated=None,              # Points to the preferred replacement DataParser (see below)
    row_handler=parse_my_exchange,    # Called once per row; use this for simple row-by-row parsers
    all_handler=None,                 # Called with all rows at once; use when rows must be correlated
    consolidate_type=ConsolidateType.PARSER_MATCH,  # NEVER | HEADER_MATCH | PARSER_MATCH
    newest_first=False,           # If True, rows are reversed before parsing
)
```

Either `row_handler` or `all_handler` must be provided, not both.

### row_handler vs all_handler

| Handler | When to use |
|---|---|
| `row_handler` | Each row is self-contained (most parsers) |
| `all_handler` | Rows must be correlated across the file — e.g. combining separate buy and sell rows into a single `Trade`, or matching a fee row to its parent trade by reference ID |

**`row_handler` signature:**
```python
def parse_my_exchange(data_row: "DataRow", parser: DataParser, **kwargs: Unpack[ParserArgs]) -> None:
```

**`all_handler` signature:**
```python
def parse_my_exchange(data_rows: List["DataRow"], parser: DataParser, **kwargs: Unpack[ParserArgs]) -> None:
```

A typical `all_handler` iterates `data_rows`, calls a private `_parse_my_exchange_row()` function, and uses `data_row.parsed = True` to mark rows that have already been consumed (important when grouping related rows).

### Dynamic Header Matching

Header columns can be:

- A **string**: exact match required.
- **`None`**: wildcard — matches any value in that position (the matched value is discarded).
- A **callable** (e.g. a compiled regex `match`): called with the actual header value; if it returns a truthy result, the column matches. The match objects from all callable columns are collected into `parser.args` (a list) in order, accessible inside the handler.

Example — matching a variable currency column:

```python
DataParser(
    ...,
    header=["Date", re.compile(r"Amount \((\w+)\)").match, "Fee"],
    row_handler=parse_my_exchange,
)
```

Inside the handler, `parser.args[0].group(1)` gives the matched currency symbol.

### Multiple Parsers per File

A single parser file can and often does register **multiple `DataParser` objects** to handle different export versions from the same exchange. All of them typically point to the same handler function. The converter tries each registered parser against the file header in turn until one matches.

### Backward Compatibility

**Never modify the `header` list of an existing `DataParser`.** Exchanges regularly add or change columns in their exports, but users may still have older export files. If a new export format is detected:

- Add a **new `DataParser` object** alongside the existing one, pointing to the same (or updated) handler.
- Leave the original `DataParser` unchanged so that old export files continue to work.

### The deprecated Parameter

`deprecated` is used when an exchange changes **which export type** they recommend — not just the format of an existing one. For example, if an exchange moves from a basic "Trades CSV" to a richer "Account Statement" download:

```python
old_parser = DataParser(
    ...,
    name="My Exchange Trades",
    header=["Date", "Pair", ...],
    deprecated=new_parser,        # Points to the preferred replacement
    row_handler=parse_old,
)

new_parser = DataParser(
    ...,
    name="My Exchange Statement",
    header=["Timestamp", "Type", ...],
    row_handler=parse_new,
)
```

The `deprecated` marker causes the converter to warn the user that they should switch to the newer export type. It does **not** mean the old format is broken — it still parses correctly.

### DataRow Fields

| Field | Type | Description |
|---|---|---|
| `row_dict` | `Dict[str, str]` | Primary access pattern: `{header_col: value}` |
| `row` | `List[str]` | Raw CSV values by position |
| `line_num` | `int` | 1-based line number in the source file |
| `timestamp` | `datetime` | Set by the parser |
| `t_record` | `Optional[TransactionOutRecord]` | The output record; set to `None` to skip the row |
| `worksheet_name` | `str` | Excel worksheet name for this row; initialised from `parser.worksheet_name` but can be overridden per-row inside the handler |
| `tx_raw` | `Optional[TxRawPos]` | Column positions of tx hash / source / destination address |
| `parsed` | `bool` | Set to `True` when a row has been consumed (used in `all_handler` for multi-row matching) |
| `failure` | `Optional[Exception]` | Set on parse error; the row is reported but not converted |

`TxRawPos(tx_hash_pos, tx_src_pos=None, tx_dest_pos=None)` takes column index positions from `parser.in_header`.

### TransactionOutRecord Fields

```python
TransactionOutRecord(
    t_type=TrType.TRADE,              # Required
    timestamp=data_row.timestamp,     # Required
    buy_quantity=Decimal("0.5"),      # Populate for BUY_TYPES and TRADE
    buy_asset="BTC",
    buy_value=None,                   # Leave as None — price tool fills this in
    sell_quantity=Decimal("1000"),    # Populate for SELL_TYPES and TRADE
    sell_asset="GBP",
    sell_value=Decimal("1000"),       # Provide fiat value if available from exchange data
    fee_quantity=Decimal("0.001"),    # Optional for any type
    fee_asset="BTC",
    fee_value=None,
    wallet="My Exchange",
    note="",
)
```

Leave `buy_value`, `sell_value`, and `fee_value` as `None` for crypto assets — the price tool will look up the historical GBP value. If the exchange already provides a fiat value, populate it to skip the price lookup.

### TrType — Transaction Types

**BUY_TYPES** — populate `buy_quantity` and `buy_asset`:

`Deposit`, `Unstake`, `Mining`, `Staking-Reward`, `Interest`, `Dividend`, `Income`, `Gift-Received`, `Fork`, `Airdrop`, `Referral`, `Cashback`, `Fee-Rebate`, `Loan`, `Margin-Gain`, `Margin-Fee-Rebate`

**SELL_TYPES** — populate `sell_quantity` and `sell_asset`:

`Withdrawal`, `Stake`, `Spend`, `Gift-Sent`, `Gift-Spouse`, `Charity-Sent`, `Lost`, `Loan-Repayment`, `Loan-Interest`, `Margin-Loss`, `Margin-Fee`

**Both** — populate both buy and sell fields:

`Trade`

> `Staking` is **deprecated** — use `Staking-Reward` instead.

### Error Handling in Parsers

The standard pattern for an `all_handler` outer loop:

```python
def parse_my_exchange(data_rows, parser, **kwargs):
    for data_row in data_rows:
        try:
            _parse_my_exchange_row(parser, data_row)
        except DataRowError as e:
            data_row.failure = e
        except (ValueError, ArithmeticError) as e:
            if config.debug:
                raise
            data_row.failure = e
```

- `DataRowError` (and its subclasses) always sets `data_row.failure` — the row is reported with the error highlighted.
- `ValueError` / `ArithmeticError` re-raises in debug mode (to give a full traceback) but stores as `failure` in normal operation.

**Exceptions available in `conv/exceptions.py`:**

| Exception | Use |
|---|---|
| `UnexpectedTypeError(col_num, col_name, value)` | Unknown transaction type string |
| `UnexpectedContentError(col_num, col_name, value)` | Unexpected column value |
| `MissingValueError(col_num, col_name)` | Required field is empty |
| `MissingComponentError(col_num, col_name, value)` | Component data missing |
| `UnexpectedTradingPairError(col_num, col_name, value)` | Unrecognised trading pair |
| `UnknownCryptoassetError(filename, worksheet)` | Can't identify asset from filename |
| `UnknownUsernameError(filename, worksheet)` | Can't identify username from filename |

`col_num` is the zero-based column index. Use `parser.in_header.index("Column Name")` to get it.

### Registering a New Parser

1. Create a new file in `src/bittytax/conv/parsers/`.
2. Add the import to `src/bittytax/conv/parsers/__init__.py`.
3. At module level, instantiate one or more `DataParser` objects.

---

## Merger Architecture

Mergers handle cases where post-processing across **multiple files** is needed — for example, correlating staking and unstaking events that span separate export files.

Mergers live in `src/bittytax/conv/mergers/` and follow the same implicit-registration pattern as parsers — instantiating a `DataMerge` object at module level registers it.

```python
DataMerge(
    name="My Exchange",
    parsers={
        FileId("my_exchange_trades"): {"req": DataMerge.MANDATORY, "obj": trades_parser},
        FileId("my_exchange_ledger"): {"req": DataMerge.OPTIONAL, "obj": ledger_parser},
    },
    merge_handler=merge_my_exchange,
)
```

`DataMerge.match_merge()` is called after all files are parsed. If all `MANDATORY` parsers matched (and at least one `OPTIONAL` matched), the `merge_handler` is called with `Dict[FileId, DataFile]`.

---

## Debug Mode

All three tools accept a `--debug` flag which enables verbose per-row tracing to stderr, formatted with yellow ANSI colour. Inside a parser, output debug lines like this:

```python
if config.debug:
    sys.stderr.write(
        f"{Fore.YELLOW}conv: row[{parser.in_header_row_num + data_row.line_num}] {data_row}\n"
    )
```

Debug mode also changes exception handling: `ValueError` and `ArithmeticError` re-raise with a full traceback instead of being stored as `data_row.failure`.

---

## Writing Tests

Tests are in `tests/`. The existing tests in `tests/parsers/` are **integration tests** that call live exchange APIs to verify that parser helper functions (e.g. `_split_trading_pair()`) handle all current symbols correctly. They do not use mocks.

The test suite is run with:

```
pytest -q --maxfail=1 tests
```

Automated tests are **optional** for parser PRs, but **manual testing is required**. After making changes, verify the parser output is correct by running the converter and piping the result into the accounting tool:

```
bittytax_conv --format CSV sample.csv | bittytax --audit --nopdf
```

The audit produces final balances for each asset which you can manually verify against the exchange or wallet. This assumes you have parsed your complete transaction history.
