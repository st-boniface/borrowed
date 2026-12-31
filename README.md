# Borrowed & Lent

A local-first record of things shared between people.

![Borrowed & Lent in the browser](docs/preview.jpg)

## MVP contract

- Record something you lent or borrowed, the other person's name, an optional return date, and a note.
- Accept item handoffs from Household Inventory through `borrowed://add?itemId=…&name=…`.
- Keep an optional inventory reference without copying or owning inventory quantity.
- Open the linked source item again with `inventory://open?itemId=…`.
- Mark a loan returned idempotently and retain simple local history.
- Persist records on-device with AsyncStorage.
- No account, contact harvesting, social graph, feed, analytics, ads, or cloud dependency.

## Boundary

This app owns loan history. Household Inventory remains authoritative for the physical item and its quantity.

## Links with other apps

Opened by other apps:

- `borrowed://add?itemId=<id>&name=<name>` starts a record for an item of Household Inventory.

Opens in other apps:

- `inventory://open?itemId=<id>` shows the linked item in Household Inventory.

Ids stay references: the app that an item comes from keeps owning it. In a browser the same links lead to the web versions, for example `borrowed://` to `https://st-boniface.github.io/borrowed/#`. What follows the `#` stays in the browser.

## Development

```sh
bun install
bun run start   # Expo development server
bun run verify  # tests, type check and web build
```

## License

[MIT](LICENSE)
