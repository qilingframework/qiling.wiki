
# Installation

This guide provides instructions for installing the Qiling Framework. We recommend using a virtual environment to avoid conflicts with system-wide packages.

## Prerequisites

* Python 3.6 or later
* `pip` package manager

## Installation from PyPI

The recommended way to install Qiling is from the Python Package Index (PyPI) using `pip`:

```bash
pip install qiling
```

## Installation from Source

To install Qiling from source, clone the repository from GitHub and install the required dependencies:

```bash
git clone https://github.com/qilingframework/qiling.git
cd qiling
git submodule update --init --recursive
pip install -r requirements.txt
python setup.py install
```

## Verifying the Installation

To verify that Qiling has been installed correctly, you can run the following command:

```bash
qltool -h
```

This should display the help menu for the Qiling command-line tool.
