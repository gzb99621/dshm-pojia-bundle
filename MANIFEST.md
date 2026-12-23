# dshm-pojia-bundle MANIFEST

目标：DSHM 1.2.1（应用 1010042）· DSH 内核 0.3.0-rc.4+dshm.50

| 文件 | 字节 | SHA256 |
|---|---:|---|
| `package.json` | 587 | `52adb0ad2d179f44f98d9610ecb9201097d897a10df0e1f70985e7bc232ef4df` |
| `index.js` | 167 | `f6f70dbab4f857235a92d51ccf531184db3bd283455f0ee6764d0fdc4c5ef0cb` |
| `cordis.patch.yml` | 20595 | `3a1a8f2c8473dfbf6fcc4dd338ebd9051f3e553ef0c6f000a41b0d35e60479d0` |
| `README.md` | 3431 | `0506e42f844f9d84b5c370f4a765ebda5842ea39991b697bc5aab629e4600196` |
| `INSTALL.md` | 2746 | `a32de459c8d4e22c8e25cf7a87dec42a5185653c92393e82d7fc276a37756fbd` |

- preset id: `dsh-pojia-v6`（「破甲模式 v6.5」，order 3，24 行端侧 standard 插件表）
- 安装：DSHM 设置 → 插件 → 安装插件 → 填 `github.com/gzb99621/dshm-pojia-bundle` → 完全退出重开 → 设置 → Agent 预设选「破甲模式 v6.5」→ 新会话发 `破甲自检`
- 6.5.2：适配 DSH 0.3.0-rc.4（24 行表，tool-office → tool-document，新增 tool-cordis / tool-plugin-market），workflow 两行禁用，默认预设指向 dsh-pojia-v6
