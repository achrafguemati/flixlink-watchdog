# FlixLink Watchdog

Read-only public watchdog for the FlixLink health heartbeat.

## Workflows

- `Health watchdog` — hourly at minute 5. Calls the authenticated FlixLink
  health endpoint and fails when the heartbeat is missing, stale, or unhealthy.
- `Keepalive` — monthly on the first day. Commits `.keepalive` so GitHub does
  not disable scheduled workflows after 60 days of repository inactivity.

## Required secrets

Set both in this repository under **Settings → Secrets and variables → Actions**:

- `FLIXLINK_HEALTH_URL` = the private health endpoint. The value is stored only
  in repository secrets.
- `FLIXLINK_HEALTH_TOKEN` = the matching bearer token. The value is stored only
  in repository secrets.

Neither value is stored in this repository. Do not paste either into a file,
issue, pull request, or workflow log.

## Rotating the token

1. Generate a new random bearer token. Do not write it to a tracked file.
2. Update the token in the private deployment's secret store.
3. Redeploy the private deployment so the new secret takes effect.
4. Update `FLIXLINK_HEALTH_TOKEN` in this repository and in the private
   repository's Actions secrets.
5. Re-arm the private health alarm with the authenticated health check.
6. Dispatch this workflow manually and confirm the run is green.

## Manual verification

```bash
gh workflow run health-watchdog.yml
gh run list --workflow=health-watchdog.yml --limit 5
```

A green run means the health endpoint returned HTTP 200 with a fresh, healthy
heartbeat. The workflow reports only pass or fail.
