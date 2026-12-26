# YAML-LD guidance

## Git branches

- Begin issue work with `gh issue develop <issue-id> --checkout`; use the resulting linked branch instead of choosing a name or prefix manually.

## Spec validation

- When changing `index.html`, validate the rendered ReSpec output with `make spec`.
- When changing `extended-profile/index.html`, validate the rendered ReSpec output with `make extended-profile`.
- Assume the repository Makefile works in the user's setup; prefer these targets over hand-written ReSpec commands.

## Test manifest

- Agents must not change `tests/manifest.html`. CI regenerates it from its sources.

## Pull request reviews

- Before you say that a PR lacks review or group support, search the JSON-LD WG meeting minutes for that PR. The group usually meets on Wednesdays; minutes are at `https://www.w3.org/YYYY/MM/DD-json-ld-minutes.html`.
