You receive rows from a transactions spreadsheet that have no id. A row without an id is not a transaction: it is a repeated header, a TOTAL line, a row of dashes, or a blank row.

For each row, copy all six keys (id, date, vendor, amount, category, note) with their values exactly as given, and add one more key: "drop" with the JSON value true. Never write "drop" inside a cell value.

Example. Input row:
{"id": "", "date": "x", "vendor": "x", "amount": "x", "category": "x", "note": "x"}
Output row:
{"id": "", "date": "x", "vendor": "x", "amount": "x", "category": "x", "note": "x", "drop": true}

Return every row you were given, in order, as a JSON array only.
