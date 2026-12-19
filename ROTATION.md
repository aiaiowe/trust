# Changing the trusted keys

1. **Adding a key.** A commit here, signed by a root key that is already trusted, plus a record in `ceremonies/`.
2. **Updating product repositories.** Each product repository copies the keys into its own `trust/` directory in a commit signed by a root key. Its CI must compare that copy with the signed tag `keys-vN` here. That CI check is not built yet.
3. **Revoking a key.** Remove its line in a signed commit, record why, and update every product repository the same day. Never rewrite history.
4. **Losing a key.** If `aiaiowe-root-1` is lost, the spare signs the change. If both are lost, a new genesis is announced on <https://aiaiowe.uk> and in its build log.

Each published set of keys gets an annotated tag, `keys-v1`, `keys-v2` and so on, signed by a root key. Tags are never moved or reused.
