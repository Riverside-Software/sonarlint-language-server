# Agent instructions

## Riverside fork

This repository is Riverside Software's fork of SonarSource's sonarlint-language-server.

- `origin` = Riverside-Software fork, `upstream` = SonarSource
- One branch per upstream release: `OpenEdge-x.y` (e.g. `OpenEdge-6.0`)
- Depends on the matching fork of sonarlint-core (`../sonarlint-core`, branches `OpenEdge-x.y`, versions `x.y.99001`)

To merge new upstream releases, use the `merge-upstream` skill (`/merge-upstream [tag]`).

**Never push** unless explicitly asked.
