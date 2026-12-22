# ChipForge docs

Source of [docs.chipforge.io](https://docs.chipforge.io), built with [Mintlify](https://mintlify.com).

## Structure

| Folder | Content |
|---|---|
| `guides/` | How the subnet works: quests, scoring, rewards, FAQ |
| `miners/` | Miner guide |
| `validators/` | Validator guide |
| `technical/` | Architecture, evaluation flow, evaluator, weights, security |
| `api-reference/` | Challenge server API |
| `whitepaper/` | The original 2025 white paper |

Navigation and redirects are in `docs.json`.

## Preview locally

```bash
npm i -g mint
mint dev            # http://localhost:3000
mint broken-links   # check internal links
```

## Writing rules

- Explain how things work; do not copy values that change per quest (limits, score to beat, reward settings). Point to the leaderboard or `GET /api/v1/public/rules`.
- Scoring stays generic: it changes every quest.
- A rule change on the subnet updates the matching page here.

## Publishing

Changes pushed to the default branch are deployed automatically by Mintlify.
