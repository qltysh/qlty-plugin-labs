# qlty-plugin-labs

Experimental [Qlty](https://qlty.sh) plugins. Qlty uses them on its own repositories, and you're welcome to use them on yours. Checks that prove broadly useful may graduate into the plugins built into the Qlty CLI.

This repository is also a working example of a Qlty custom plugin source. `source.toml` enables nothing, so adding the source only makes its plugins available, and each repository turns on the ones it wants.

## Using it

Add the source and enable a plugin in the repository's `.qlty/qlty.toml`:

```toml
[[source]]
name = "labs"
repository = "https://github.com/qltysh/qlty-plugin-labs"
branch = "main"

[[plugin]]
name = "shell-length"
```

To try a local checkout of this repository, replace `repository` and `branch` with `directory = "/path/to/qlty-plugin-labs"`.

## Plugins

### shell-length

Flags shell scripts longer than 100 lines, the limit in Google's Shell Style Guide. A script that long is a program, and belongs in a general-purpose language.

The issue covers the whole file, so on a pull request it is reported whenever the change touches a script over 100 lines, including when lines inserted near the top push it over. Exclude scripts you aren't ready to shorten. It runs `awk` and needs no runtime.

Exempt existing scripts in each repository, not here:

```toml
[[exclude]]
plugins = ["shell-length"]
file_patterns = ["scripts/legacy-deploy.sh"]
```

## License

MIT. See [LICENSE.md](LICENSE.md).
