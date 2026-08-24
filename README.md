# jbang-catalog

My [JBang](https://www.jbang.dev/) catalog. Because this repository is named
`jbang-catalog`, JBang resolves aliases in it from the account name alone — no
`jbang catalog add`, no configuration:

```bash
jbang diderot@sunix --help          # run it
jbang app install diderot@sunix     # or install it as a real `diderot` command
```

## Aliases

| Alias | What it is |
|-------|------------|
| `diderot` | [Package manager for AI agent skills](https://github.com/sunix/diderot) — Helm-style manifests and lockfiles over git and OCI registry sources |

Each alias points at the `diderot.jar` attached to the project's latest GitHub Release,
so `@sunix` always resolves to the newest published version. `"java": "21+"` lets JBang
select or provision a suitable JDK.

See [JBang's aliases & catalogs documentation](https://www.jbang.dev/documentation/jbang/latest/alias_catalogs.html)
for how the resolution works.
