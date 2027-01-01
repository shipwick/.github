# .github

What the repositories of the Shipwick organization have in common: the files
GitHub falls back to, the organization's profile, and the settings every
repository has.

## Defaults

GitHub uses these for every repository that does not have its own:

- [SECURITY.md](SECURITY.md): how to report a vulnerability.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to send a change.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): how we treat each other.

[profile/README.md](profile/README.md) is what
[github.com/shipwick](https://github.com/shipwick) shows.

## Repository settings

Every repository is set up the same way. A new one gets these settings before
its first pull request; a change to one of them is made in all repositories
and written here.

| Setting | Value |
|---|---|
| Merging | Squash only; the commit takes the title and the body of the pull request |
| Auto-merge | Allowed |
| Branches | Deleted after the merge |
| `main` | The ruleset [main.json](rulesets/main.json) |
| Dependabot | Alerts and security updates |
| Secret scanning | On, with push protection |
| Private vulnerability reporting | On |

The repositories that publish releases, `shipwick` and `deploy`, also have:

| Setting | Value |
|---|---|
| `v*` tags | The ruleset [release-tags.json](rulesets/release-tags.json) |
| Immutable releases | On: the tag and the files of a published release cannot be changed |

## Rulesets

The files in `rulesets/` are imported under
*Settings → Rules → Rulesets → New ruleset → Import a ruleset*. GitHub does not
read them from here: after a change to one, apply it to each repository.

- `main.json`: the default branch cannot be deleted or force-pushed, and its
  history is linear. History that was public stays what it was.
- `release-tags.json`: only repository administrators can create, move or
  delete `v*` tags. The installer, the Homebrew formula and workflows that use
  `shipwick/deploy@v1` run what such a tag points to.

## Problems

A problem with Shipwick itself belongs in
[shipwick/shipwick](https://github.com/shipwick/shipwick/issues); one with
these files, in this repository's issues.

## Security

Report vulnerabilities privately: [SECURITY.md](SECURITY.md).

## License

[Apache License 2.0](LICENSE).
