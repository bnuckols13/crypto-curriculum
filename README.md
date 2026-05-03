# crypto-curriculum

Operational artifacts for the cryptography branch of Brian Nuckols's hacker-artist
learning lab. Sage notebooks, Python projects, Cryptopals solutions, Anki decks,
and the eventual journalism artifact live here.

The interactive curriculum interface lives at
**[briannuckols.com/lab/cryptography](https://briannuckols.com/lab/cryptography/)**.
This repo is the workspace; that page is the dashboard.

## Layout

| Directory | Purpose |
| --- | --- |
| `python/`     | Python projects from the Python track. seo-content-research re-architect, concurrent hashing CLI, Hesitation Media library, integrations. |
| `sage/`       | Sage notebooks. Classical ciphers, hash schemes, RSA / DH / ElGamal toy implementations and their attacks, ECC. |
| `cryptopals/` | Cryptopals challenge solutions, Set 1 → Set 6. |
| `anki/`       | Anki source files (CSV / `.apkg`) for the spaced-repetition layer. Definitions, theorem statements, named structures. |
| `artifact/`   | The Q4 capstone — the cryptographic component of the Trustless Journalism Protocol that ships under Hesitation Media. |
| `capstones/`  | Quarterly capstone submissions: Q1 cipher tournament, Q2 Merkle archival CLI, Q3 RSA-with-attacks notebook, Q4 artifact + threat model. |

## Cadence

- Daily: ten-minute Anki review, ten-minute Öcalan reading, plus whatever the day's track work is.
- Sunday evening: weekly build-log post at briannuckols.com/lab/cryptography/log/. Honest about what shipped, what didn't, what surprised.
- End of each quarter: capstone submission. Notebook here; writeup in the build log.
- End of year: artifact in production, threat-model document published.

## License

Code: MIT. Curriculum prose: CC BY 4.0 (attribution to Brian Nuckols /
Hesitation Media). The Trustless Journalism Protocol artifact carries its own
license terms documented in `artifact/LICENSE` once it ships.

---

Started: 2026-05-03. Year 1 of the cryptography branch.
