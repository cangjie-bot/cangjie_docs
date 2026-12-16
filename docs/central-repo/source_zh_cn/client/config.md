# 中心仓客户端配置

仓颉项目管理工具 `cjpm` 集成了中心仓客户端功能，因此需要在本地安装仓颉 `SDK` 并进行中心仓相关配置。

## 安装仓颉工具链

请参阅[仓颉 SDK 安装指南](https://gitcode.com/Cangjie/cangjie_docs/blob/dev/docs/dev-guide/source_zh_cn/first_understanding/install.md)安装并验证本地仓颉环境。

## 仓库配置

`cjpm` 通过配置文件 `cangjie-repo.toml` 进行中心仓相关配置，其格式如下：

```toml
[repository.cache]
  path = "/path/to/repository/cache"                  # 本地存放路径

[repository.home]
  registry = "https://pkg.cangjie-lang.cn/registry"   # 中心仓 url
  token = "user-token"                                # 用户个人 token
```

其中，各配置字段含义如下：

- `repository.cache.path`: 配置中心仓在本地的缓存路径：
    - 配置的路径可以为绝对路径或相对路径，若为相对路径，则为相对当前 `cangjie-repo.toml` 的路径；
    - 若配置项为空，则 `Linux/macOS` 上最终生效的路径为 `$HOME/.cjpm`，`Windows` 上最终生效的路径为 `%USERPROFILE%\.cjpm`；
    - `cjpm` 在此路径下的 `repository` 目录中按仓库分别缓存索引和源码。
- `repository.home.registry`: 配置中心仓仓库地址 (https://pkg.cangjie-lang.cn/registry)，用于与中心仓进行上传下载相关的通信。
- `repository.home.token`: 配置用户个人 token，用于在上传制品包时进行用户认证。

用户可在如下三个位置配置 `cangjie-repo.toml`，在用户执行 `cjpm` 相关指令后，`cjpm` 将按照如下的顺序依次搜索对应位置是否存在 `cangjie-repo.toml`，直到找到为止：

1. 模块内与 `cjpm.toml` 同级目录的 `cangjie-repo.toml`；
2. 用户目录下 `.cjpm` 目录内的 `cangjie-repo.toml`，`Linux/macOS` 上为 `$HOME/.cjpm/cangjie-repo.toml`，`Windows` 上为 `%USERPROFILE%\.cjpm\cangjie-repo.toml`；
3. 仓颉 `SDK` 中 `tools/config` 目录下的 `cangjie-repo.toml`，仓颉 `SDK` 中默认存在该文件，其中所有配置为默认值。

## 中心仓缓存目录

假设 `repository.cache.path` 的实际生效路径为 `CACHE_PATH`，`cjpm` 按以下结构存放中心仓缓存。

```text
${CACHE_PATH}/repository/<key>-<urlhash>/
├── index/     # 制品索引
└── source/    # 制品包源码
```

`<key>` 是仓库配置名，当前为 `[repository.home]` 中的 `home`。`<urlhash>` 由 `cjpm` 根据 `registry` 中的仓库地址计算。计算前，`cjpm` 会去掉地址末尾的一个 `/`，因此 `https://pkg.cangjie-lang.cn/registry` 和 `https://pkg.cangjie-lang.cn/registry/` 共用缓存。

切换到其他仓库地址后，`cjpm` 使用独立的缓存目录。切回原地址时，可以复用原有缓存。

> **升级提示**
>
> 新版 `cjpm` 不会自动迁移旧版存放在 `repository/index` 和 `repository/source` 下的缓存。升级后，如需离线构建，请先联网构建一次项目，以缓存所需的索引和源码。
