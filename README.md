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

None yet.

## License

MIT. See [LICENSE.md](LICENSE.md).
