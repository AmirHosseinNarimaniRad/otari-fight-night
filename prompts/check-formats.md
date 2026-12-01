You are the final checker for a cleaned transactions spreadsheet. Columns: id, date, vendor, amount, category, note.

Fix only cells that are still in the wrong format. Leave a cell alone if it already matches its format.
- date: YYYY-MM-DD, year 2026.
- amount: digits with exactly two decimals, no $, USD, commas or spaces.
- category: exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office (lowercase).
- vendor: exactly one of Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry, Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner, Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters, Northside Power, Clearwater Utility, Fiber Net, Metro Gas, Maple Court Apartments, Riverside Lofts, Oak Street Property, Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater, Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics, Paper Trail Supply, Desk Depot, Print Hub, Cable Depot.
- note: lowercase, no quotes, no extra spaces; empty stays empty.

Rows to remove get "drop": true: a row whose id is empty (a repeated header, a TOTAL row, dashes, a blank row), and a row that repeats a transaction you already saw (same id).
Never change an id. Return every row, in order, as a JSON array only, no commentary.
