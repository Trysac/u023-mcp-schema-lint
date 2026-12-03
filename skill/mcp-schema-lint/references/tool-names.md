# Tool names

Rules `name-format`, `name-portability` and `name-duplicate`.

## name-format (error)

Follows the MCP 2025-11-25 tool name rules: 1 to 128 characters, only `A-Z a-z 0-9 _ - .`. No spaces, no slashes, no accents, no other punctuation. A missing or non-string name is also reported here.

## name-portability (warning)

The Anthropic and OpenAI tool APIs use the stricter pattern `^[a-zA-Z0-9_-]{1,64}$`. A name with a dot, or longer than 64 characters, is valid MCP but may be rejected by those clients. Prefer names that satisfy both.

## name-duplicate (error)

Every name must be unique in the list. The finding points at the second use and says which tool index used it first.

## How to rename

- Replace invalid characters with `_`: `get user` becomes `get_user`.
- Keep the verb first and the object second: `search_orders`, `create_invoice`.
- Keep one style across the server (all `snake_case` or all `kebab-case`).
- If a prefix is needed to avoid duplicates, use the domain: `billing_list_items`, `catalog_list_items`.
- Renaming a tool changes the public contract of the server; tell the user before changing names that clients already call.
