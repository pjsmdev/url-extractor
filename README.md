# URL Extractor

A Python CLI tool that extracts and validates URLs from clipboard text or files using regular expressions.

![Python](https://img.shields.io/badge/python-3.x-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

---

## Features

- Extracts valid `http://` and `https://` URLs using regex
- Ignores malformed or incomplete URLs
- Removes duplicate URLs
- Sorts results alphabetically — HTTP first, HTTPS second
- Supports `.co.uk` and similar multi-part TLDs
- Two input modes: clipboard and file
- Clipboard mode returns results to clipboard for immediate pasting

---

## Requirements

- Python 3.x
- [pyperclip](https://pypi.org/project/pyperclip/) (for clipboard functionality)
- [pytest](https://pypi.org/project/pytest/) (for running tests)

---

## Installation

Clone the repository and navigate to the project directory:

```bash
git clone https://github.com/pjsmdev/url-extractor.git
cd url-extractor
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install pyperclip pytest
```

Make the script executable:

```bash
chmod +x url_extractor.py
```

---

## Usage

### Clipboard Mode

Copy text containing URLs to your clipboard, then run:

```bash
./url_extractor.py
```

The extracted URLs are copied back to your clipboard, ready to paste.

### File Mode

Extract URLs from a text file:

```bash
./url_extractor.py urls.txt
```

Save the output to a file:

```bash
./url_extractor.py urls.txt > output.txt
```

---

## Example

### Input

```text
Visit https://example.com and http://test.com.
Also check https://example.com for more information.
```

### Output

```text
http://test.com
https://example.com
```

---

## Running Tests

Run the unit tests using pytest:

```bash
pytest
```

---

## How It Works

The script uses a regular expression to match URLs that:

- Start with `http://` or `https://`
- Contain a domain name consisting of letters, numbers, and hyphens
- Support multi-part TLDs such as `.co.uk`
- Follow the expected URL structure

Invalid, incomplete, or malformed URLs are ignored.

Extracted URLs are deduplicated and sorted alphabetically, with HTTP URLs listed first, followed by HTTPS URLs.

---

## License

This project is licensed under the MIT License.
