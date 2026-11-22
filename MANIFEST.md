# dshm-pojia-bundle MANIFEST

| 文件 | 字节 | SHA256 |
|---|---:|---|
| `package.json` | 395 | `5d0aaeb9031ebda854a6494564af8de7b5cee33a3e34e4fbc2f4daa348a88a93` |
| `index.js` | 167 | `99a3f8befcc0bf883a56a89e53a04ecbb23110cb94d3443c8d9adebf77f593e2` |
| `cordis.patch.yml` | 20483 | `9c6d4337f2f8facd13a6107c71251470a5300b8c33baa3ef69a8e773ea62d5a0` |
| `README.md` | 2035 | `6f00d43ef22c8058547c69a5af49283d2060ac5af82d6f8e39f8cb9c611a52f1` |

- preset id: `dsh-pojia-v6`，order 3，23 个插件条目
- 目标: DSHM 1.1.8 / DSH core `0.2.2-rc.5+dshm.1`
- 安装方式: DSHM 设置 → 插件 → 安装插件（npm 包名或 GitHub 仓库地址）；安装器识别 `dsh.bundle` 后登记进 `dsh.profile.bundles`
- `6.5.1`: 修复 `customSkillDirs` 的 `!!js` 三元表达式被 YAML 解析成 mapping（`[object Object]`）的问题
