# dsh-web-tune

[![ci](https://github.com/xyx-cmd-maker/dsh-web-tune/actions/workflows/ci.yml/badge.svg)](https://github.com/xyx-cmd-maker/dsh-web-tune/actions/workflows/ci.yml)
[![English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7-English-0969da)](README.md) [![中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3-%E4%B8%AD%E6%96%87-e34f26)](README.zh-CN.md)

一个 DeepSeek Harness 的 profile bundle，用来调整两个由其他 bundle 拥有的配置行：它把
[`dsh-free-search`](https://www.npmjs.com/package/dsh-free-search) 的引擎池固定为 `auto`，并让
web seam 保持在出厂的 provider 上，这样安装
[`dsh-tinyfish`](https://www.npmjs.com/package/dsh-tinyfish) 时不会悄无声息地接管每一次搜索和每一次抓取。

它不提供任何服务、工具或界面。这个 bundle 存在的目的就是携带一份 patch 文件，`index.js` 是故意留空的。

## 为什么需要它

DeepSeek Harness 通过叠加补丁层来组合一个 profile：先按列表顺序应用
`dsh.profile.bundles` 里的每个 bundle，然后应用 profile 自己的 `cordis.patch.yml`。
后面的层胜出；补丁会整体替换某一行的 `config` 对象，而不是按 key 合并。

`dsh-tinyfish` 自带一份补丁，把两个 web provider 都指向自己：

```yaml
- id: web
  config:
    searchProvider: tinyfish
    fetchProvider: tinyfish
```

对于一个只做 TinyFish 的包来说，这很合理；但它会在安装那一刻改变两个全局决策。
没有配置 TinyFish 凭据时，`web_search` 和 `web_fetch` 会失败，而 free-search 插件
也不会再被用于搜索，因为 seam 不再指向它。

想换一种安排的 host，只能在更靠后的层里覆盖这些行。这个 bundle 做的正是这件事。
它 README 里关于选择 provider 的那一节说的是同一回事，给出的也是同样的补丁形状。

## 安装

```sh
# 跟踪默认分支
dsh plugin --profile <profile> add github:xyx-cmd-maker/dsh-web-tune

# 或者钉住某个 release —— 这是做稳定配置时想要的方式
dsh plugin --profile <profile> add github:xyx-cmd-maker/dsh-web-tune#v1.0.0
```

`main` 还会带上文档和 CI 的改动，所以跟踪它意味着 checkout 会因为不影响行为的原因移动。
tag 不会。

这个 bundle 必须排在 `dsh.profile.bundles` 的最后，因为补丁层按列表顺序应用，而它必须排在
被它覆盖的 bundle 之后。`dsh plugin add` 会把它追加到末尾，所以全新安装时它本来就在最后。
如果把它装在 `dsh-free-search` 或 `dsh-tinyfish` 之前，覆盖会悄无声息地失效。

重启 Harness，或者让插件管理器重新加载这一层。

## 它设置什么

```yaml
- insert:
    - id: web-tune
      name: dsh-web-tune
      config: {}

- id: web-search-free
  config:
    provider: auto
    disabledEngines: []
    bingMarket: zh-CN
    fetchProviderTakeover: false

- id: web
  config:
    searchProvider: deepseek-official
    fetchProvider: http
```

四个决定，每一个都是刻意的：

`provider: auto` 会在已启用的引擎之间路由，并在某个失败时回退。固定某个引擎就是单点故障：
例如 DuckDuckGo 在某些网络下不可达并返回连接错误，会让钉死在 `ddg` 的配置什么都返回不了。

`fetchProviderTakeover: false` 阻止搜索插件同时把 `fetch` 也改指到别处。它的默认值是
`true`，会把抓取路由到它自己的抽取器。

`searchProvider: deepseek-official` 是出厂的默认值，而不是某个引擎 id。`dsh-free-search`
会在运行时接管这个字段，同时它仍然读作那个默认值，所以搜索仍然走免费池。在这里写一个具体的
provider id，会在插件之后被禁用时留下悬空引用——这正是它自己的 patch 文件记录过的失败。

`fetchProvider: http` 让抓取留在内置的 provider 上。除了请求本身，没有任何东西离开本机。

## 把抓取切到 TinyFish

web seam 对整个进程只保存一个 fetch provider；没有按请求的覆盖。改它是一次配置变更，
只需要改一次。

编辑 `cordis.patch.yml`：

```yaml
- id: web
  config:
    searchProvider: deepseek-official
    fetchProvider: tinyfish
```

然后重新安装，让这一层重新排在最后：

```sh
dsh plugin --profile <profile> remove dsh-web-tune
dsh plugin --profile <profile> add github:xyx-cmd-maker/dsh-web-tune
```

TinyFish 需要有凭据才有用。请通过 Harness 的凭据服务或插件自己的设置卡片来存它，
不要写进这个文件。

如果你更希望只有一个 provider、完全不切换，那么有 key 之后就是这样一种安排：
TinyFish 处理需要 JavaScript 的页面，free-search 继续负责搜索。只有在你介意普通页面
URL 留在本机时，保留 `http` 才是更好的选择。

## 卸载

```sh
dsh plugin --profile <profile> remove dsh-web-tune
```

移除它会恢复 `bing` 作为 free-search 引擎，并让 `dsh-tinyfish` 接管 web provider，
也就是这个 bundle 出现之前的状态。如果你两个都不想要、只想拿出厂的 provider，
先移除 `dsh-tinyfish`。

## 兼容性

`engines.dsh` 是 `>=0.2.0 <0.3.0`。在 DSH `0.2.1-rc.2` 上测试过。

它覆盖的行属于其他包。如果 `dsh-free-search` 改名 `provider` 或去掉
`fetchProviderTakeover`，这里的对应项就会失效；一行 config 里的未知 key 会被忽略而不是
致命错误，所以失效的表现是一个设置悄悄不起作用。大版本升级后，请检查插件自己的配置 schema。

## 检查

```sh
node --check index.js
node scripts/check_manifest.mjs
python3 -c "import yaml; yaml.safe_load(open('cordis.patch.yml'))"
```

`check_manifest.mjs` 不依赖任何东西，并且检查的不只是语法：manifest 自洽，它列出的每个文件
都存在，patch 里仍然写着 `provider: auto`、`fetchProviderTakeover: false`、
`searchProvider: deepseek-official`、`fetchProvider: http`。这四行就是整个 bundle 的目的，
所以删掉任何一行都是回归，即使 YAML 仍然合法。

这三条命令在每次 push 和 pull request 时都会在 CI 里运行。

## 许可

MIT。见 [LICENSE](LICENSE)。
