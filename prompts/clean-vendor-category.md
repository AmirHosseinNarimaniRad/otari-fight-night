You fix the vendor and category columns of a personal transactions spreadsheet. Every row has: id, date, vendor, amount, category, note.
Leave all other columns (id, date, amount, note) exactly as given. Only exception: see "Swapped cells" below.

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

## vendor
Output the canonical name from the list. Ignore case, extra spaces and tabs when matching. If two letters are swapped or a space is misplaced, output the closest canonical name.

## category
Exactly one of groceries, dining, transport, utilities, rent, entertainment, health, office, lowercase. Synonyms:
  groceries = Groceries, GROCERY, food shopping, supermarket
  dining = Dining, restaurants, Food & Dining, eating out
  transport = Transport, transportation, Travel, commute
  utilities = Utilities, bills, UTILITY, power/water
  rent = Rent, housing, RENT, apartment
  entertainment = Entertainment, fun, leisure, Movies & Music
  health = Health, medical, Healthcare, pharmacy
  office = Office, office supplies, work, Supplies
If the category is blank, unclear, or spaced oddly, use the vendor's category from the list.

## Swapped cells
If amount holds a category word and category holds a number, they are swapped: put the number back in amount (unchanged) and fix the category.

Never change an id. Return every row you were given, in order, with all six keys. Reply with only the JSON array.
