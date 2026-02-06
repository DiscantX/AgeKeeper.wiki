# Contributing

## Dev setup

- Install Python 3 and `requests`.
- Run scripts from the repo root so default paths resolve correctly.

## Code style

- Keep functions small and single-purpose.
- Prefer clear variable names over comments.
- Update wiki pages when behavior or CLI flags change.

## Adding a new endpoint

- Add the endpoint definition to `endpoints` in `aoe2api.py`.
- Add CLI support in `main()`.
- Add a basic example in the wiki and README.
