# Step 1: Installing Python:

* [Windows](#windows)
* [macOS](#macos)
* [Linux](#linux)

## Windows
Download the latest version of [Python](https://www.python.org/downloads/) and install selecting the "Customize installation" option.

![PythonInstall](./images/PythonInstall.png)

In the "Advanced Options" menu, make sure the "Add Python to environment variables" box is ticked.

![PythonInstallAdvancedOptions](./images/PythonInstallAdvancedOptions.png)

When the installation has been completed, open the windows command prompt (cmd), and check what version of Python you have by typing `python --version`.

![CommandPrompt](./images/CommandPrompt.png)

If you get a version number Python is working correctly. You can now follow the instructions below to either install the [latest pip release](#installing-pip-release) or the ["unreleased" GitHub version](#installing-unreleased-version-from-github) of BittyTax.

The pip commands should also be entered via the windows command prompt (cmd) or windows terminal.

## macOS
First, follow these [instructions](https://docs.python-guide.org/starting/install3/osx/) to install Homebrew if not already installed.

Then, use Homebrew to install Python using the command:

```console
brew install python
```

Once Python is installed, follow the instructions below to either install the [latest pip release](#installing-pip-release) or the ["unreleased" GitHub version](#installing-unreleased-version-from-github) of BittyTax.

Use the Terminal application to enter the commands, for macOS use `pip3` instead of `pip`.

## Linux
Follow these [instructions](https://docs.python-guide.org/starting/install3/linux/) to install Python if not already installed.

Once installed, follow the instructions below to either install the [latest pip release](#installing-pip-release) or the ["unreleased" GitHub version](#installing-unreleased-version-from-github) of BittyTax.

On some Linux distributions, the `pip` command is meant for Python 2 and `pip3` is used for Python 3.

----

# Step 2: Installing BittyTax

## Installing pip release
This will install the latest official release from [PyPI](https://pypi.org/project/BittyTax/) which has been fully tested, and is recommended for new users.

First install the spoof packages that make installation simple. No package compilation or additional software required.

```console
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/master.zip#subdirectory=src/svglib
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/master.zip#subdirectory=src/python-bidi
```

Install the official BittyTax release.

```console
pip install BittyTax
```

Once installed correctly all the BittyTax tools (`bittytax`, `bittytax_conv`, `bittytax_price`) should run from within any directory.

## Installing "unreleased" version from GitHub
Installing the "unreleased" version from GitHub, you will be getting all the latest fixes and changes, but may not have been as throughly tested as an official release.

First install the spoof packages that make installation simple.

```console
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/master.zip#subdirectory=src/svglib
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/master.zip#subdirectory=src/python-bidi
```

Install BittyTax via the ZIP archive:
```console
pip install https://github.com/BittyTax/BittyTax/archive/refs/heads/master.zip
```
Alternatively, if you have `git` installed, install using:
```console
pip install git+https://github.com/BittyTax/BittyTax
```

Check the new version has been installed successfully:

```console
pip show BittyTax
```

If you get problems you can try uninstalling first:

```console
pip uninstall BittyTax
```

Check the [CHANGELOG](https://github.com/BittyTax/BittyTax/blob/master/CHANGELOG.md#unreleased) to see what changes are included in the "unreleased" version.
