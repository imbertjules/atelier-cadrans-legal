# atelier-cadrans-legal — guide for coding assistants

Public legal pages for the software published by Atelier Cadrans: three plain
HTML files served with GitHub Pages. There is no build step, no dependency and
no script. See `README.md` for the one-paragraph summary.

## Where things live

| Path | Role |
|---|---|
| `index.html` | hub page linking to the other two |
| `privacy.html` | privacy policy for CursorAtelier, English first, then French (`lang="fr"`, anchor `#fr`) |
| `publisher.html` | publisher information |
| `README.md` | what the repository is |

Each page carries its own inline `<style>` block; there is no shared
stylesheet.

## Checking a change

There are no automated tests, no linter and no CI. Open the edited page in a
browser, check both language sections, and read `git diff`. Say so if you could
not open the page.

## Project rules

- Everything in this repository is published as is, this file included: no
  secret, no private address, no draft text.
- These are legal texts: do not state a fact about data collection or about the
  publisher that the request did not supply.
- `privacy.html` holds the English and the French text in one file, each with
  its own "last updated" line: a change to one language is mirrored in the
  other, and both dates move together.
- The pages are static today: no script, no external resource, no shared
  stylesheet. The only outbound link is to this repository's issue tracker.
- The history's commit messages are in French.
