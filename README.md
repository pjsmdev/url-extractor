# URL Extractor

A Python CLI tool that extracts URLs from clipboard text or files using regular expressions.

![Python](https://img.shields.io/badge/python-3.x-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

---

## Features

- Extracts HTTP and HTTPS URLs using regular expressions
- Extracts URLs that match the expected regular expression pattern
- Removes duplicate URLs using case-insensitive comparison
- Sorts results alphabetically — HTTP first, HTTPS second
- Supports multi-part TLDs such as `.co.uk`
- Supports clipboard and file input
- Clipboard mode copies extracted URLs back to the clipboard for immediate pasting

---

## Requirements

- Python 3.x
- [pyperclip](https://pypi.org/project/pyperclip/) — clipboard functionality
- [pytest](https://pypi.org/project/pytest/) — running tests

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

Install dependencies:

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

Copy text containing URLs to your clipboard and run:

```bash
./url_extractor.py
```

Extracted URLs are copied back to the clipboard, ready to paste.

### File Mode

Extract URLs from a text file and print the results to the terminal:

```bash
./url_extractor.py urls.txt
```

Save the extracted URLs to a file:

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
HTTP
------------------------------
http://test.com

HTTPS
------------------------------
https://example.com
```

---

## Running Tests

Run the unit tests using pytest:

```bash
pytest
```

The project includes 17 tests covering URL extraction, duplicate removal, sorting, and output formatting.

---

## How It Works

The script uses a regular expression to extract URLs that:

- Start with `http://` or `https://`
- May include the `www.` prefix
- Contain a domain name consisting of letters, numbers, and hyphens
- Support multi-part TLDs such as `.co.uk`
- May include a path

Extracted URLs are deduplicated using case-insensitive comparison and sorted alphabetically, with HTTP URLs listed first, followed by HTTPS URLs.

---

## Limitations

- URL extraction relies on regular expressions and does not perform comprehensive URL validation.
- Extracted URLs are not checked for reachability or availability.
- Only HTTP and HTTPS URLs are supported.
- The regular expression supports a limited domain and TLD structure.

---

## License

This project is licensed under the MIT License.
