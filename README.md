Installers.

## Branches

Work branches from `integration` and merges back into it by pull request. A green `integration` releases itself to
`main` as a `release/*` pull request (Right-Design-Group/.github `release-path.yml`), and `main` returns into
`integration`, and into `develop` where it exists. `main` takes `release/*` and `hotfix/*` pull requests only.
