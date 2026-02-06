# Troubleshooting

## Requests module missing

If you see `ModuleNotFoundError: No module named requests`:

```bash
pip install requests
```

## Rate limiting or slow responses

- Reduce request frequency with `--request-interval`.
- Increase backoff settings with `--back-off-delay` and `--back-off-multiplier`.
- For long runs, always use `--resume` so you can recover from interruptions.

## 404 or empty responses

- Some match IDs do not have a replay available.
- The scraper treats 404 as a normal outcome and continues.

## File write errors

- Confirm you can write to the output folder.
- Change the destination folder in `aoe2api.py` defaults or use `--output`.
