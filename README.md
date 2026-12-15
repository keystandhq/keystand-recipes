# Keystand recipes

[Keystand](https://keystand.dev) gets an API key from a website you are already signed in to and saves it where
your app reads it. This repo holds the recipes it follows.

## What a recipe is

A recipe is a small JSON file for one website. It lists the clicks that create an API key there: which page to
open, which button to press, where the new key shows up. It is data only, never code. It holds no keys, no
passwords and nothing about your account.

## How the files are laid out

- `<site>.json`: one recipe per site, for example `groq.json`. These are the files people edit.
- `v2/<site>.json`: the same recipes in a newer format. They are generated from the files above, never edited by
  hand.
- `LICENSE`: the licence (CC-BY-4.0).

## How to read one

A made-up example for a site called `example`:

```json
{
  "site": "example",
  "domains": ["example.com"],
  "envVar": "EXAMPLE_API_KEY",
  "startUrl": "https://console.example.com/keys",
  "steps": [
    { "action": "click", "selector": null, "text": "Create key" },
    { "action": "fill", "selector": "input[name=\"name\"]", "value": "{label}" },
    { "action": "click", "selector": null, "text": "Save", "mints": true },
    { "action": "readKey", "prefix": "ex_", "selector": null }
  ],
  "learnedBy": "maintainer",
  "verified": { "level": "lifecycle", "at": "2026-01-01", "notes": "" }
}
```

- `domains`: the only websites this recipe may act on. Keystand refuses to click anywhere else.
- `envVar`: the name your app reads the key from.
- `startUrl`: the page where the keys are listed.
- `steps`: what to do, in order. `{label}` is filled in with a name for the new key.
- `"mints": true`: the one click that creates the key. Keystand never presses it twice.
- `readKey`: read the new key from the page. It goes straight to your chosen place; nobody prints it.
- `verified.level`: how far we tested it. `lifecycle` means we made a key, used it and deleted it.

Some recipes also have `check` (how to test that a key still works) and `revoke` (how to delete it on the site).
The full format is in [docs/recipes.md](https://github.com/keystandhq/keystand/blob/main/docs/recipes.md).

## How recipes reach you

1. A maintainer makes or fixes a recipe and tests it in their own account.
2. It is checked by the Keystand linter, then reviewed.
3. The reviewed recipes are signed and published as one feed file.
4. Keystand downloads the feed and checks the signature before it uses anything in it.

Nothing sent in by someone else is signed as it is. A maintainer always tests it again first.

## Report a broken recipe or ask for a site

Open an issue at [keystandhq/keystand](https://github.com/keystandhq/keystand/issues). When a recipe fails,
Keystand prints a link that fills in the details for you. It never includes your keys, emails or page contents.

## Known issues

Four recipes (trigger-dev, e2b, composio, logfire) have parts of one account's own web address in their URLs. The
linter warns about them. They will be learned again in a separate account.

## Licence

The recipes are under [CC-BY-4.0](LICENSE). Keystand itself is in
[keystandhq/keystand](https://github.com/keystandhq/keystand).
