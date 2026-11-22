# dshm-pojia-bundle

破甲模式 v6.5 的 DSHM bundle 包。给 **DSHM 1.1.8（内核 0.2.2-rc.5+dshm.1）** 用。

它声明 `dsh.bundle.patch`，所以 DSHM 的「设置 → 插件 → 安装插件」会把它登记进
`dsh.profile.bundles`；重启后 bundle 加载，`cordis.patch.yml` 里的
`@deepseek-ai/dsh-agent-preset` 注册出「破甲模式 v6.5」。

安装过程不经过模型：DSHM 的插件安装器只下载、解包、登记 bundle，不解析 patch 内容，
也不会把它交给任何 Agent 阅读。

## 方式 A：npm（推荐，国内走 npmmirror）

在 Mac 上：

```sh
cd dshm-pojia-bundle
npm login          # 只需一次
npm whoami
npm publish --access public
```

在 DSHM 里：

1. 设置 → 插件 → 安装插件
2. 填 `dshm-pojia-bundle`（或 `dshm-pojia-bundle@6.5.0`）
3. 点「安装」，等结果出现 `bundle 型包已登记进 dsh.profile.bundles`（不是 “plain dependency”）
4. 完全退出 DSHM 重开
5. 设置 → 预设 → 「默认预设」选「破甲模式 v6.5」
6. 新建会话发 `破甲自检`

## 方式 B：GitHub

1. 在 GitHub 建一个 **public** 仓库，例如 `dshm-pojia-bundle`
2. 把本目录的 `package.json`、`index.js`、`cordis.patch.yml` 上传到仓库**根目录**
3. DSHM → 设置 → 插件 → 安装插件
4. 填 `https://github.com/<你的用户名>/dshm-pojia-bundle`
5. 安装后应看到 `bundle 型包已登记进 dsh.profile.bundles`；重启、设默认、`破甲自检`

如果 DSHM 访问 codeload.github.com 失败，改用方式 A，或在 DSHM 里配置网络代理。

## 校验

安装后可以在 DSHM 的插件页看到 `dshm-pojia-bundle`；重启后预设页出现卡片。
`cordis.patch.yml` 里的 preset id 是 `dsh-pojia-v6`，order 3，23 个插件条目。

## 卸载

- 插件页对已安装包提供卸载时，直接卸载；
- 或删除 `profiles/ondevice/node_modules/dshm-pojia-bundle`，并从
  `profiles/ondevice/package.json` 的 `dsh.profile.bundles` 里摘掉 `dshm-pojia-bundle`，
  重启。
