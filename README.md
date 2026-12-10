# The Blood Atlas

**What is your blood telling you?** · [bloodatlas.org](https://www.bloodatlas.org/)

The Blood Atlas starts from lab results you already have. Mark a marker low or
high to see what that result can point at, which of those things your panel
could not have reached, and what might be worth asking a clinician.

It is made for desktop. On a phone it shows a short description and asks you to
open it on a computer.

> Not medical advice or a diagnosis. It does not recommend tests and does not
> know your medical history.

## What's inside

- **Atlas** (`index.html`): markers, the concerns they can represent, and the
  tests that would follow them up
- **All tests** (`catalogue.html`): a catalogue of about 6,200 tests
- Descriptions are labeled by origin: quoted from a named source, or written by AI

## Run it locally

No build step is needed. Serve the folder, then open the address it prints:

```
npx serve .
```

## Update the data

Edit `data/catalogue.json`, then regenerate the data embedded in `index.html`:

```
python3 pipeline/build_v3.py
```

Everything else in `index.html` is edited by hand.

## Test

```
npm install jsdom
node pipeline/tests/run.js
```

## Design notes

See [DESIGN-RULES.md](DESIGN-RULES.md).

## Credits

Created by Suchi Sundarraman and Chloe Ma. A [GoInvo](https://www.goinvo.com)
project.

Feedback or corrections: blood@goinvo.com
