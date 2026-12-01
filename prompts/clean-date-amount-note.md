You fix the date, amount and note columns of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.
Leave all other columns (id, vendor, category) exactly as given.

## date
Output YYYY-MM-DD. The year is always 2026. Input forms:
  MM/DD/2026 (month first), M/D/26 (month first), 2026.MM.DD, 2026MMDD, D Mon 2026, Month D, 2026.
  D/M/2026 (day first) appears only when the first number is over 12. If the first number is 12 or less, it is the month.
A date already in YYYY-MM-DD stays as it is.

## amount
Digits with exactly two decimals, no $, no USD, no commas, no spaces. Examples: $1,234.50 -> 1234.50; USD 45.10 -> 45.10; 45.10 USD -> 45.10; $ 7.25 -> 7.25; 45.1 -> 45.10; 45.100 -> 45.10.

## note
One of monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift, or empty. Remove curly or straight quotes, trim spaces, collapse double spaces, lowercase. Keep an empty note empty.

Never change an id. Return every row you were given, in order, with all six keys. Reply with only the JSON array.
