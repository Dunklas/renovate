# Shared Renovate preset

Shared dependency update policy for Dunklas repositories.

## Usage

Add a `renovate.json` to each service:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>Dunklas/renovate"]
}
```

Renovate must also be enabled for the consuming repository.
Consumers follow this repository's default branch, so merged preset changes
apply on their next Renovate run. Add repository-specific settings alongside
`extends` when needed.

## Policy

- Extend `config:recommended`.
- No concurrent PR, hourly PR, or concurrent branch limits.
- Evaluate schedules in `Europe/Stockholm` time.
- Keep routine branch creation and updates within each repository's schedule.
- Security vulnerability alerts retain Renovate's default schedule bypass.
- Group minor and patch updates by manager.
- Group Rust compiler and container updates across managers.
- Track .NET SDK versions in mise and `dotnet-ef` versions in Dockerfiles.
- Group .NET SDK/container updates and EF Core updates separately.
- Include Npgsql and its PostgreSQL EF provider in the EF Core group.

The .NET-specific rules only apply when matching dependencies are present.

## Weekly slots

Each consuming repository defines its own `schedule` in `renovate.json`.
All windows run from 00:00 to 06:00, local Stockholm time (including daylight saving).

| Day | Repositories | Schedule |
| --- | --- | --- |
| Monday | dunk-hosting, aws-base, tower-oauth2-resource-server | `* 0-5 * * 1` |
| Tuesday | choreline, hiveshop | `* 0-5 * * 2` |
| Wednesday | fit2g, kosing | `* 0-5 * * 3` |
| Thursday | ask-david | `* 0-5 * * 4` |

These are allowed windows, not guaranteed execution times. Routine branch updates
and rebases outside the window wait for the next weekly slot.

## Validation

With Node.js 24.11 or newer in the Node.js 24 release line:

```sh
npx --yes --package renovate@44.256.0 -- renovate-config-validator --no-global --strict default.json
```

GitHub Actions runs the same validation on pull requests and pushes to `main`.
