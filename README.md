# AIAIOWE trust root

The public keys AIAIOWE trusts, and the genesis commit of each repository they govern. It also records which builds of our dashboard server we have put live. This repository holds no code and no private keys.

| File | What it lists |
| :- | :- |
| `trust/allowed_signers` | Root keys. They alone may change this repository, and they accept work onto `main` in every AIAIOWE repository. |
| `products/agent_signers` | Keys our AI agents sign with. They can propose work in product repositories and never accept it. Much like [Jackie at the council meeting](https://www.bbc.co.uk/news/uk-england-manchester-60913569), they have no authority here. |
| `products/genesis` | The genesis commit ID of each product repository. |
| `builds/metrics.txt` | Every build of the dashboard server since 24 December 2026, with its commit ID and SHA-256. |
| [`ROTATION.md`](ROTATION.md) | How keys are added, revoked and replaced. |
| `ceremonies/` | A record of each time root keys were created or changed. |

## Check a product repository

1. Get this repository's own genesis commit ID from a source other than GitHub.
2. Check this repository's history against that ID with [`trustcheck`](https://github.com/aiaiowe/sensor/blob/main/docs/trust.md).
3. Take the product's genesis ID from `products/genesis`, and check the product repository with it.
4. Compare the keys in the product's `trust/` directory with the ones here.

## Check the dashboard's build

1. Sign in at <https://metrics.aiaiowe.uk>. At the foot of the page, open the line that starts with `SHA-256`.
2. Compare all 64 characters, and the commit ID, with the last entry in `builds/metrics.txt`. Use the line for the platform the page names.
3. Check this repository's history with `trustcheck`, as above. It shows that a root key signed every entry, and `git log -p builds/metrics.txt` shows that none was changed or removed.

If the page shows a build that isn't the last entry, a deploy may be in progress: the entry is added just after a build goes live. If it still differs an hour later, please report it.

A match shows that the server reports a build we signed for. It does not show that the server is honest: it reports the value about itself, so a hacked server could show the right one. The server's source is not public at the moment, so you can't yet rebuild it yourself to get the same SHA-256.

## Why product repositories keep a copy of the keys

`trustcheck` reads the keys trusted at each point from the history it is checking, so a repository can be verified offline and an old commit is judged by the keys of its time. This repository is the authority. If a copy in a product repository differs, treat that as a fault and report it.

## What this does not prove

* There are two root keys, a main key and a spare, with one holder. Either can change this repository. The spare protects against losing a key, not against misuse by the holder.
* A separate repository does not add a second person. It makes a key change visible on its own, away from code changes.
* An older copy of this repository also verifies. Compare the head commit ID with another source.
