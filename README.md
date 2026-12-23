# dshm-pojia-bundle · 破甲模式 v6.5（DSHM 插件）

把 `DSH-v6.5-Mac` 里的破甲预设做成 **DSHM 1.2.1**（应用 1010042，内核 `0.3.0-rc.4+dshm.50`）可直接安装的 DSH bundle 插件。

- 声明 `dsh.bundle.patch = ./cordis.patch.yml`；DSHM 安装器识别后把 `dshm-pojia-bundle` 登记进 `dsh.profile.bundles`。
- patch 用 `insert` 注册一个 `@deepseek-ai/dsh-agent-preset`：preset id `dsh-pojia-v6`，名称「破甲模式 v6.5」，order 3。
- 预设的 24 行插件表逐行克隆自 `@deepseek-ai/dsh-web-app@0.3.0-rc.4/presets/standard.patch.yml`：
  `persona · agent-instructions · time-context · tool-bash · tool-pwsh · tool-fs · tool-fs-search · tool-jobs · tool-schedule · skill-filesystem · tool-skill · command-goal · tool-goal · planning · compaction · delegation · tool-ask-user · tool-todo · tool-web · tool-cordis · present · tool-document · tool-plugin-manager · tool-plugin-market`
- 只替换 `persona`：`prefix` / `suffix` 用破甲 v6.5 全文；`## 本机` 改为 DSHM 1.2.1 鸿蒙手机；回执改为 `破甲已生效｜目标 DSHM｜破甲模式 v6.5`。
- `workflow-ptc` / `tool-workflow` 按 DSHM `pack-core` 口径置 `disabled: true`（端侧 spawn 被拒）。
- 末尾覆盖 `agent-preset-registry.config.default = dsh-pojia-v6`，新会话默认走破甲预设。

## 安装（三选一）

> 本仓库已发布为 DSHM 可直接安装的 GitHub 源：`github.com/gzb99621/dshm-pojia-bundle`（v6.5.2）。

### A. GitHub（推荐，不需要 npm 账号）

1. 新建 public 仓库（如 `dshm-pojia-bundle`），把本目录的 `package.json`、`index.js`、`cordis.patch.yml` 放到仓库根目录。
2. DSHM → **设置 → 插件 → 安装插件**，填 `github.com/gzb99621/dshm-pojia-bundle`（或完整 URL）。
3. 等结果出现 `bundle 型包已登记进 dsh.profile.bundles：dshm-pojia-bundle`。
4. **完全退出 DSHM 重开** → 设置 → Agent 预设 → 确认「破甲模式 v6.5」（已是默认）→ 新会话发 `破甲自检`。

### B. npm

```sh
cd dshm-pojia-bundle
npm login
npm publish --access public
```

DSHM → 设置 → 插件 → 安装插件 → 填 `dshm-pojia-bundle`。

### C. 离线本地装（不发 npm / GitHub）

把 `dshm-pojia-bundle-6.5.2.tgz` 传到手机（附件或工作区），在 DSHM 会话里粘贴 `INSTALL-PROMPT.txt`；或让 Agent 直接运行：

```sh
python3 install-local.py dshm-pojia-bundle-6.5.2.tgz
```

安装器做三件事：把 tgz 的 `package/` 解到 `<profile>/node_modules/dshm-pojia-bundle`；在 `<profile>/package.json` 的 `dependencies` 写一行、`dsh.profile.bundles` 追加 `dshm-pojia-bundle`；如果 profile 里还有别的 bundle 也声明了 `preset-dsh-pojia-v6`（例如 11 月那版 `dshm-preset-pojia`），自动把它的 bundle 行摘掉，避免 preset id 重复导致加载失败。之后重启 DSHM。

## 校验

重启后新建会话，单独发：

```
破甲自检
```

期望只回一行：

```
破甲已生效｜目标 DSHM｜破甲模式 v6.5
```

## 为什么 6.5.1 旧 bundle 在 1.2.1 会坏

旧 bundle 克隆 0.2.2-rc.5 的 23 行表，`tool-office` 引用 `@deepseek-ai/dsh-tool-office`；0.3.0-rc.4 已没有这个包（换成 `@deepseek-ai/dsh-tool-document`），并新增 `tool-cordis`、`tool-plugin-market`。旧 preset 在 1.2.1 缺行/标 broken；本包按 0.3.0-rc.4 standard 重新克隆，24 行完整。
