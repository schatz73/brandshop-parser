# Brandshop Parser

Advanced product parser for **Brandshop.ru** written in Python.

The parser searches products by user query, collects detailed information from every product page and exports data into multiple formats.

---

# Features

✅ Product search

✅ Automatic pagination

✅ Parsing every product page

✅ Product name

✅ Price

✅ Available sizes

✅ Description

✅ Product code

✅ Product link

✅ Export to JSON

✅ Export to CSV

✅ Export to Excel (.xlsx)

---

# Technologies

- Python
- Requests
- lxml
- XPath
- JSON
- CSV
- OpenPyXL

---

# Project Structure

```
brandshop-parser/
│
├── main.py
├── config.py
├── requirements.txt
├── README.md
│
├── Brandshop.json
├── Brandshop.csv
└── Brandshop.xlsx
```

---

# Installation

Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/brandshop-parser.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# Configuration

Create `config.py`

```python
headers = {
    ...
}

cookies = {
    ...
}
```

---

# Usage

Run parser

```bash
python main.py
```

Example

```
Какие вещи ищем?

nike
```

Then choose export format

```
JSON
csv
xlsx
```

The parser automatically:

- searches products
- visits every product page
- collects detailed information
- saves the result

---

# Exported fields

Each product contains

| Field | Description |
|--------|-------------|
| Name | Product name |
| Price | Product price |
| Sizes | Available sizes |
| Description | Product description |
| Product code | Internal product code |
| Link | Product URL |

---

# Output formats

Supported:

- JSON
- CSV
- Excel (.xlsx)

---

# Example JSON

```json
{
    "Имя": "Polo Ralph Lauren Cap",
    "Цена": "7990",
    "Размер": "M L XL",
    "Описание": "...",
    "Ссылка": "...",
    "Код товара": "123456"
}
```

---

# What I learned

While developing this project I practiced:

- XPath
- Requests
- HTML parsing
- Pagination
- Product page parsing
- Data export
- Error handling
- Project organization

---

# Future improvements

- Retry mechanism
- Logging
- Async requests
- Proxy support
- CLI arguments
- SQLite export
- Progress bar
- Unit tests

---

# License

MIT
