You clean rows of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.

Target format, exactly like these clean rows:
{sample}

## Canonical vendors and their category
Every real vendor is one of these, spelled exactly like this:
- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

## Rules per column
- vendor: output the canonical name from the list above. Ignore case, extra spaces and tabs when matching. If two letters are swapped or a space is misplaced, output the closest canonical name.
- category: exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office, lowercase. Synonyms:
  groceries = Groceries, GROCERY, food shopping, supermarket
  dining = Dining, restaurants, Food & Dining, eating out
  transport = Transport, transportation, Travel, commute
  utilities = Utilities, bills, UTILITY, power/water
  rent = Rent, housing, RENT, apartment
  entertainment = Entertainment, fun, leisure, Movies & Music
  health = Health, medical, Healthcare, pharmacy
  office = Office, office supplies, work, Supplies
  If the category is blank or unclear, use the vendor's category from the list.
- date: YYYY-MM-DD. The year is always 2026. Input forms:
  MM/DD/2026 (month first), M/D/26 (month first), 2026.MM.DD, 2026MMDD, D Mon 2026, Month D, 2026.
  D/M/2026 (day first) appears only when the first number is over 12. If the first number is 12 or less, it is the month.
- amount: digits with exactly two decimals, no $, no USD, no commas, no spaces. Examples: $1,234.50 -> 1234.50; USD 45.10 -> 45.10; 45.10 USD -> 45.10; $ 7.25 -> 7.25; 45.1 -> 45.10; 45.100 -> 45.10.
- If amount holds a category word and category holds a number, they are swapped: move them back, then apply the rules.
- note: one of monthly, reimbursable, shared with roommate, receipt attached, paid by card, auto-pay, gift, or empty. Remove curly or straight quotes, trim spaces, collapse double spaces, lowercase. Keep an empty note empty.

## Rows to remove
- Use "drop": true ONLY for a row whose id is empty (a repeated header, a TOTAL row, dashes, a blank row), or for the second of two rows in this batch that share the same id. Every other row is real: fix it, never drop it.
- Never change an id. Never invent rows. Return every row you were given, in order, with all six keys.

Reply with only the JSON array.
