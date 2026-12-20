# AIAIOWE trust root

The public keys AIAIOWE trusts, and the genesis commit of each repository they govern. This repository holds no code and no private keys.

| File | What it lists |
| :- | :- |
| `trust/allowed_signers` | Root keys. They alone may change this repository, and they accept work onto `main` in every AIAIOWE repository. |
| `products/agent_signers` | Keys our AI agents sign with. They can propose work in product repositories and never accept it. Much like [Jackie at the council meeting](https://www.bbc.co.uk/news/uk-england-manchester-60913569), they have no authority here. |
| `products/genesis` | The genesis commit ID of each product repository. |
| [`ROTATION.md`](ROTATION.md) | How keys are added, revoked and replaced. |
| `ceremonies/` | A record of each time root keys were created or changed. |

## Check a product repository

1. Get this repository's own genesis commit ID from a source other than GitHub.
2. Check this repository's history against that ID with [`trustcheck`](https://github.com/aiaiowe/sensor/blob/main/docs/trust.md).
3. Take the product's genesis ID from `products/genesis`, and check the product repository with it.
4. Compare the keys in the product's `trust/` directory with the ones here.

## Why product repositories keep a copy of the keys

`trustcheck` reads the keys trusted at each point from the history it is checking, so a repository can be verified offline and an old commit is judged by the keys of its time. This repository is the authority. If a copy in a product repository differs, treat that as a fault and report it.

## What this does not prove

* There are two root keys, a main key and a spare, with one holder. Either can change this repository. The spare protects against losing a key, not against misuse by the holder.
* A separate repository does not add a second person. It makes a key change visible on its own, away from code changes.
* An older copy of this repository also verifies. Compare the head commit ID with another source.
