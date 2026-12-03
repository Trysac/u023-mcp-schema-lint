# Description quality

Rules `description-missing` and `description-quality`.

## What is flagged

- `description-missing` (error): the description is absent, not a string, or blank.
- `description-quality` (warning), any of:
  - shorter than `minDescriptionChars` (default 20 characters);
  - equal to the tool name, ignoring case;
  - one of the generic phrases `does stuff`, `tool`, `helper`, `todo` (trailing `.` or `!` ignored).

Passing the check is a minimum. It does not prove the description is good.

## How to write one

1. Start with what the tool does, in one verb phrase: "Searches the product catalog by keyword."
2. Say what it returns: "Returns up to 50 items with id, name and price."
3. Say when to use it, and when not to: "Use before create_order to find the item id. Not for stock levels; use get_stock."
4. Mention side effects and permissions: "Read only." or "Sends an email; cannot be undone."
5. Keep it short. Every character is sent to the model on each request, so cut filler and repeated parameter text.

## Before and after

- Before: `"helper"`
- After: `"Converts an amount between two currencies using the daily rate. Read only. Returns the converted amount and the rate used."`

- Before: `"does stuff"`
- After: `"Lists the open support tickets of one customer, newest first. Use to answer status questions. Read only."`

Never invent behaviour. Rewrite descriptions only from what the tool really does; if unsure, ask the user or read the handler code.
