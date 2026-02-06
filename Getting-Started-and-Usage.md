# Getting Started and Usage

This page merges quick start, normal usage, and replay scraping.

## Requirements

- Python 3
- `requests` installed (`pip install requests`)
- Internet access to the Age of Empires API

## Quick start

Download a replay ZIP:

```bash
python aoe2api.py replay --match-id 453704442 --profile-id 199325 --output replays --unzip --remove-zip
```

Fetch match details:

```bash
python aoe2api.py match-details --match-id 453704442 --profile-id 199325
```

## Common CLI commands

- `replay` downloads a match replay ZIP.
- `match-details` fetches match details for a match ID.
- `player-stats` fetches full player stats for a match.
- `player-match-list` fetches a player's recent matches.
- `player-campaign-stats` fetches campaign stats for a player.
- `leaderboard` fetches leaderboard data with filters.
- `endpoint` fetches a raw endpoint by name.

Example calls:

```bash
python aoe2api.py player-stats --match-id 453704442 --profile-id 199325
python aoe2api.py player-match-list --profile-id 199325 --match-type 3
python aoe2api.py leaderboard --region 7 --match-type 3 --page 1 --count 100
```

## Replay scraper

The scraper walks a range of match IDs and downloads replay ZIPs.

Scrape a short range in ascending order:

```bash
python replay_scraper.py --start_id 450000000 --end_id 450000050 --request-interval 5
```

Scrape a range in descending order with exponential backoff:

```bash
python replay_scraper.py --start_id 453704499 --end_id 453700000 --count-backwards --back-off-delay 20 --back-off-multiplier 2 --max-back-off-delay 300
```

Resume a previous run:

```bash
python replay_scraper.py --resume --start_id 450000000 --end_id 450010000 --request-interval 5
```

## Notes

- The replay endpoint requires both `matchId` and `profileId` query parameters.
- When rate limited, the scraper backs off and retries using exponential delay settings.
