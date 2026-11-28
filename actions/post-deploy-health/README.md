# Post-deploy health and smoke

Composite action that probes a deployed Azure App Service URL with curl and fails the job on any unexpected status. It is pure bash and curl (no third-party actions). Add it as the **last** step in the deploy job, after `azure/webapps-deploy` and after any `az webapp restart` or runtime config set.

Pin callers to a version tag such as `@v1`. A `v1` tag is created only after this action is merged; do not pin to `main`.

When `azure/webapps-deploy` does not output `webapp-url` (some publish-profile deploys), pass an explicit `https://<app>.azurewebsites.net` instead.

Response bodies are discarded (they may contain PII). Only the status, content-type and size are logged. A markdown table is written to `GITHUB_STEP_SUMMARY`.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | yes | — | Base URL of the deployed app, for example the `azure/webapps-deploy` output `webapp-url`. |
| `health-path` | no | `/health` | Path to check first. Set to an empty string to skip this check and only use `extra-paths`. |
| `expected-status` | no | `200` | Expected HTTP status for `health-path`. A comma-separated list is allowed (for example `200,204`). |
| `retries` | no | `12` | Attempts per path, including the first try. App Service often needs a minute after deploy. |
| `backoff` | no | `10` | Seconds to wait between retries (constant delay, same idea as the GrokBotDir `curl --retry-delay 10`). |
| `timeout` | no | `30` | `curl --max-time` in seconds for each attempt. |
| `extra-paths` | no | (empty) | Optional newline-separated extra checks, each line `path` or `path status[,status]`. A line with only a path expects `200`. Use this for a 302 to Entra sign-in where that is normal. Lines starting with `#` are ignored. |

The action does **not** follow redirects, so a 302 can be an expected success. It retries on connection failure and on unexpected status.

## Caller example

Place this last in the deploy job. CoderGraph already restarts the app after deploy; the probe must run after that restart.

```yaml
# Example caller only — not a live workflow. Models the GrokBotDir deploy job
# after azure/webapps-deploy, including an optional 302 to Entra.
name: Example post-deploy health caller

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  deploy-app:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to Azure App Service
        id: deploy
        uses: azure/webapps-deploy@v3
        with:
          app-name: example-app
          package: ./publish

      # Put this after any az webapp restart or config set, so the probe hits the new process.
      - name: Post-deploy health and smoke
        uses: DragonCore-Canada/.github/actions/post-deploy-health@v1
        with:
          url: ${{ steps.deploy.outputs.webapp-url }}
          health-path: /health
          expected-status: "200"
          retries: "12"
          backoff: "10"
          timeout: "30"
          extra-paths: |
            /robots.txt 200
            / 302
```

## Apps without a production `/health`

Most Aspire apps in this org map `/health` and `/alive` only when `IsDevelopment()` is true. In Production those paths typically 404, or 302 to Entra when a FallbackPolicy requires sign-in. Pointing this action at `/health` without adding an anonymous liveness route would fail every deploy. Until that route exists, set `health-path` to an empty string and put a known page in `extra-paths`.

```yaml
      # Hussars today: public home page is 200. Add /health in the same PR if possible.
      - name: Post-deploy health and smoke
        uses: DragonCore-Canada/.github/actions/post-deploy-health@v1
        with:
          url: ${{ steps.deploy.outputs.webapp-url }}
          health-path: ""
          extra-paths: |
            / 200
            /robots.txt 200

      # ClearFlow (Entra FallbackPolicy): / should 302 until an anonymous /health is added.
      - name: Post-deploy health and smoke
        uses: DragonCore-Canada/.github/actions/post-deploy-health@v1
        with:
          url: ${{ steps.deploy.outputs.webapp-url }}
          health-path: ""
          extra-paths: |
            / 302
```

After this action is merged, replace GrokBotDir's inline curl with it so the org has one reference caller.

## Recommended production `/health`

For apps that should use the default `health-path: /health`, add a GrokBotDir-style anonymous liveness route (process up, no dependency probes), for example:

```csharp
app.MapGet("/health", () => Results.Ok(new { status = "ok" })).AllowAnonymous();
```

Do not expose detailed dependency health anonymously.
