# Architecture

High-level flow for the project.

## Core flow

- CLI commands in `aoe2api.py` parse args and call endpoint-specific functions.
- `download_replay` combines `fetch_replay` and `save_replay` into one step.
- `fetch_endpoint` builds a GET or POST request based on the endpoint map.
- `save_replay` writes ZIPs to disk and optionally unzips and deletes the ZIP.

## Replay scraper flow

- `replay_scraper.py` loops through match IDs in a range.
- Each ID calls `aoe2api.fetch_endpoint` for the `replay` endpoint.
- `aoe2api.save_replay` writes the replay file and handles unzip/remove.
- On rate limiting, the scraper uses exponential backoff and retries.
- Progress is saved to `scrape_state.txt` for resume support.

## Endpoints

- Endpoint definitions live in `aoe2api.py` under the `endpoints` dict.
- Each endpoint defines a URL and HTTP method.
