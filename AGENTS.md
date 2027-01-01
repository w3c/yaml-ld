# YAML-LD guidance

## Git branches

- Begin issue work with `gh issue develop <issue-id> --checkout`; use the resulting linked branch instead of choosing a name or prefix manually.

## Spec validation

- When changing `index.html`, validate the rendered ReSpec output with `make spec`.
- When changing `extended-profile/index.html`, validate the rendered ReSpec output with `make extended-profile`.
- Assume the repository Makefile works in the user's setup; prefer these targets over hand-written ReSpec commands.

## Extended profile

- `extended-profile/index.html` is an informative W3C Draft Group Note: design material for a possible future YAML-LD revision that makes more use of YAML features such as node tags. `index.html` alone defines conformance.
- Do not report a difference between the two documents as a defect, and do not change one to match the other.
- Tests in `extended-profile/tests/` exercise the Note. Do not judge them against `index.html`, and do not list them in `tests/manifest.jsonld`.

## Test manifest

- Agents must not change `tests/manifest.html` or `extended-profile/tests/manifest.html`. CI regenerates them from their sources.
- After CI adds a `Generate test manifest` commit to a PR, `gh pr checks` omits the workflow runs that wait for approval on it. List them with `gh run list --commit <sha>`, and ask a maintainer to approve them before you report that CI passed.

## Pull request reviews

- Before you say that a PR lacks review or group support, search the JSON-LD WG meeting minutes for that PR. The group usually meets on Wednesdays; minutes are at `https://www.w3.org/YYYY/MM/DD-json-ld-minutes.html`.
