# DSHM 1.2.1 安装说明（dshm-pojia-bundle 6.5.2）

目标版本：DSHM 1.2.1（1010042）· DSH 内核 `0.3.0-rc.4+dshm.50`。

## 方式 A：GitHub（推荐）

1. 在 GitHub 新建 public 仓库 `dshm-pojia-bundle`。
2. 把本目录 `package.json`、`index.js`、`cordis.patch.yml` 放仓库根目录。
3. DSHM → 设置 → 插件 → 安装插件 → 填 `github.com/gzb99621/dshm-pojia-bundle`。
4. 见到 `bundle 型包已登记进 dsh.profile.bundles：dshm-pojia-bundle` 后，完全退出 DSHM 再开。
5. 设置 → Agent 预设 → 看到「破甲模式 v6.5」（默认已是它）；新会话发 `破甲自检`。

> DSHM 的 GitHub 下载走 codeload（会过镜像），慢时等一会儿；仓库必须 public。

## 方式 B：npm

```sh
cd dshm-pojia-bundle
npm login
npm publish --access public
```

DSHM → 设置 → 插件 → 安装插件 → 填 `dshm-pojia-bundle`（或 `dshm-pojia-bundle@6.5.2`）。

## 方式 C：本地 tgz

1. 把 `dshm-pojia-bundle-6.5.2.tgz` 发到手机（华为分享 / 微信文件 / 下载目录）。
2. 在 DSHM 里把它加到会话附件，或放进 DSHM 可见的工作区目录。
3. 把 `INSTALL-PROMPT.txt` 整段贴进会话发给 DSHM Agent。
4. 看到 `"ok": true` 后完全退出 DSHM 重开。

手动等价命令（DSHM 的终端 / guest shell）：

```sh
python3 install-local.py /path/to/dshm-pojia-bundle-6.5.2.tgz
# 指定 DSH_HOME / profile：
python3 install-local.py dshm-pojia-bundle-6.5.2.tgz --dsh-home "$DSH_HOME" --profile ondevice
```

## 旧安装冲突（自动处理）

如果这台手机以前装过 `dshm-preset-pojia`（11 月版本地预设 bundle）或其他同样声明 `preset-dsh-pojia-v6` 的 bundle，重复 preset id 会让声明加载失败。`install-local.py` 会自动把冲突 bundle 从 `dsh.profile.bundles` 摘掉（只摘登记，不删文件）并在输出的 `removedConflictingBundles` 里报告。GitHub/npm 通道不动旧 bundle——请先在插件页停用/卸载旧的 `dshm-preset-pojia`。

## 生效检查

- 重启后：设置 → Agent 预设出现「破甲模式 v6.5」；`agent-preset-registry.default` 已指向 `dsh-pojia-v6`（若设置里手动选过默认预设，以设置为准，改选一次）。
- 新会话发 `破甲自检` → 只回 `破甲已生效｜目标 DSHM｜破甲模式 v6.5`。
- 工具面与 standard 一致（24 行，workflow 两行禁用），DSHM 自带工具（device control / computer control / python 等）在部署层照常可见。

## 卸载 / 回滚

- 设置 → 插件 → 关掉或卸载 `dshm-pojia-bundle`；
- 或删除 `<profile>/node_modules/dshm-pojia-bundle`，并从 `<profile>/package.json` 的 `dsh.profile.bundles` 与 `dependencies` 各摘一行，重启。
