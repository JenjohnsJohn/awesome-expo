# awesome-expo

Expo modules for resilient deep links and offline screens.

**Developer preview · MIT**

## Choose a starting point

- [Router](https://docs.expo.dev/router/introduction/) — Structure event URLs with file-based routes and test cold launch.
- [SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/) — Keep offline notes in a database with explicit migration steps.
- [SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/) — Separate small session values from the note database.
- [Linking](https://docs.expo.dev/versions/latest/sdk/linking/) — Inspect incoming URLs when custom URL routing is necessary.
- [Network](https://docs.expo.dev/versions/latest/sdk/network/) — Use network signals for messaging while still handling failed HTTP calls.

## Try it

Open a deep link while offline. Show a cached event, edit a note and restart. Check that the event and note survive while a sign-out clears user-specific content.

Search the [catalog](resources.json) with Python 3. Tests check local links and filtering. Verify compatibility, license and availability upstream before adopting.

## Check locally

```sh
python3 -m unittest
python3 search.py 'Router'
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
