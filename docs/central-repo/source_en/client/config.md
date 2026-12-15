# Central Repository Client Configuration

The Cangjie Project Manager `cjpm` integrates the central repository client functionality, therefore requiring the local installation of the Cangjie `SDK` and configuration related to the central repository.

## Install Cangjie Toolchain

Please refer to the [Cangjie SDK Installation Guide](https://gitcode.com/Cangjie/cangjie_docs/blob/dev/docs/dev-guide/source_en/first_understanding/install.md) to install and verify your local Cangjie environment.

## Repository Configuration

`cjpm` performs central repository-related configuration through the configuration file `cangjie-repo.toml`, which has the following format:

```toml
[repository.cache]
  path = "/path/to/repository/cache"                  # Local storage path

[repository.home]
  registry = "https://pkg.cangjie-lang.cn/registry"   # Central repository URL
  token = "user-token"                                # User personal token
```

The meanings of each configuration field are as follows:

* **`repository.cache.path`**: Specifies the local cache path for the central repository.
    * The configured path can be an absolute or relative path. If it's a relative path, it is relative to the current `cangjie-repo.toml` file.
    * If the configuration item is empty, the effective path on `Linux/macOS` will be `$HOME/.cjpm`, and on `Windows` it will be `%USERPROFILE%\.cjpm`.
    * Under this path, `cjpm` stores the index and source code for each registry in a separate subdirectory of `repository`.
* **`repository.home.registry`**: Configures the central repository storage address (https://pkg.cangjie-lang.cn/registry), used for upload/download communication with the central repository.
* **`repository.home.token`**: Configures the user personal token, used for user authentication when uploading artifact packages.

Users can configure `cangjie-repo.toml` in the following three locations. After a user executes a `cjpm` related command, `cjpm` will search for the presence of `cangjie-repo.toml` in the corresponding locations in the following order until found:

1. `cangjie-repo.toml` in the same directory as `cjpm.toml` within the module.
2. `cangjie-repo.toml` inside the `.cjpm` directory under the user's home directory: `$HOME/.cjpm/cangjie-repo.toml` on `Linux/macOS`, and `%USERPROFILE%\.cjpm\cangjie-repo.toml` on `Windows`.
3. `cangjie-repo.toml` in the `tools/config` directory of the Cangjie `SDK`. This file exists by default in the Cangjie `SDK` with all configurations set to default values.

## Central Repository Cache Layout

If `CACHE_PATH` is the effective value of `repository.cache.path`, `cjpm` stores the registry cache in the following directories.

```text
${CACHE_PATH}/repository/<key>-<urlhash>/
├── index/     # Artifact index
└── source/    # Package source code
```

`<key>` is the registry configuration name, currently `home` in `[repository.home]`. To compute `<urlhash>`, `cjpm` removes one trailing slash from the `registry` URL if present, then hashes the URL. For example, `https://pkg.cangjie-lang.cn/registry` and `https://pkg.cangjie-lang.cn/registry/` share the same cache.

Switching to a different registry URL selects a separate cache directory. Switching back lets you reuse the original cache.

> **Upgrading**
>
> `cjpm` does not automatically migrate caches that earlier versions stored directly in `repository/index` and `repository/source`. Before building offline after an upgrade, build your project once with the new version of `cjpm` while online to cache the required index and source code.
