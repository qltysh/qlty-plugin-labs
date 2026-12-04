# Review instructions

This repo is a public source of experimental Qlty plugins. Qlty's own repositories, and anyone else who wants them, add it with a `[[source]]` block in `.qlty/qlty.toml` and track its `main` branch, so a merge here changes what Qlty checks, and what blocks pull requests, in every one of them at once, on laptops and on Qlty Cloud. There is no build and no test suite.

@review-common.md

## Also Important here

- **`source.toml` enabling anything.** It must hold only `config_version`, so adding the source enables nothing and each repository opts in with its own `[[plugin]]` block.
- **A plugin that needs a tool Qlty Cloud may not have.** A plugin with no `runtime`, `downloads` or `releases` runs on the base shell PATH (`/usr/bin`, `/bin`), so it may call only standard POSIX tools there.
- **A change that renames a plugin or a rule key**, or moves where an issue is reported, without the PR description listing the repositories whose `[[exclude]]` or `[[plugin]]` blocks must change with it.
- **A plugin change whose PR description doesn't say how it was run**, such as `qlty check` against a repository that uses a `directory =` source pointing at this branch, and what it reported.
- **Anything that shouldn't be public.** This repo is public. A check, fixture, comment or PR description that names a private repository, an internal path or service, a credential format, or an unpatched vulnerability is Important. A check tied to an incident or to internal systems belongs inline in that repository's own `qlty.toml`.
