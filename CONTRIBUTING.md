# Contributing

Thank you for helping. For anything that changes the format, open an issue first: records that people already sealed have to keep opening.

**Found a vulnerability?** Do not open an issue. [SECURITY.md](SECURITY.md) says how to report it in private.

## Set it up

You need Node 22.12 or later.

```bash
git clone https://github.com/ledgerchatapp/ledger-record.git
cd ledger-record
npm ci --ignore-scripts
```

## Before a pull request

CI runs these, and all of them have to pass:

```bash
npm run typecheck
npm test
npm run example
```

## The rules

1. **Old records keep opening.** Do not change or remove what is in [`vectors/records.json`](vectors/records.json). A new format gets a new version and new vectors.
2. **A change to the format changes [SPEC.md](SPEC.md)** in the same pull request, and [docs/THREATS.md](docs/THREATS.md) if a risk changes.
3. **No key in a message, a preview, a log or an error**, unless SPEC.md says that it goes there.
4. **Say only what a test shows.** There is no external audit, and no text here may suggest one.

What you contribute is under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), unless you say otherwise.

Questions: `help@ledgerchat.org`
