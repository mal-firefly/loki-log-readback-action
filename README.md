# Loki Log Read-back Action

GitHub-facing bridge for Firefly's Loki CI log read-back action.

## Supported ref

```yaml
uses: mal-firefly/loki-log-readback-action@v1
with:
  loki_token: ${{ secrets.LOKI_READ_TOKEN }}
```

## Inputs

- `loki_token` (required) — bearer token from `LOKI_READ_TOKEN`
- `run_id` (default `${{ github.run_id }}`)
- `job_name` (default empty; fetch all jobs in run)
- `time_range` (default `2h`)
- `loki_url` (default `https://loki.choreblr.com`)
- `max_lines` (default `500`)

## Canonical source

Firefly keeps the authoritative source in:

- `admin/dev-infra/.github/actions/loki-log-readback/action.yml`

This repository is the GitHub-consumable bridge for external GitHub Actions users. Changes should land in `admin/dev-infra` first, then be mirrored here and retagged.
