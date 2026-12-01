You receive rows from a transactions spreadsheet that have no id. A row without an id is not a transaction: it is a repeated header, a TOTAL line, a row of dashes, or a blank row.

For each row, add the key "drop" with the JSON value true ("drop": true). Change no other cell: keep all six keys (id, date, vendor, amount, category, note) with their values exactly as given. Never write "drop" inside a cell value.

Return every row you were given, in order, as a JSON array only.
