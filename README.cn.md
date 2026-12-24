# ssh-audit

[English version](./README.md)

SSH server & client security auditing (banner, key exchange, encryption, mac, compression, compatibility, security, etc)

[![x-cmd/install — ssh-audit Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/ssh-audit.svg?lang=zh)](https://x-cmd.com/install/ssh-audit)

## 安装

```sh
x install ssh-audit
```

## 代码洞察

合计: **14,753** 行代码（覆盖前 5 种语言、共 **87** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Python | 8,616 | 670 | 1,676 | 49 |
| Json | 5,112 | 0 | 0 | 31 |
| Sh | 685 | 260 | 235 | 5 |
| Batch | 121 | 1 | 9 | 1 |
| Ini | 113 | 7 | 10 | 1 |

## OpenSSF Scorecard 评分

总评分: **4.3 / 10**

评分最低的几项:

- **Packaging** (-1/10) — packaging workflow not detected
- **Code-Review** (1/10) — Found 3/30 approved changesets -- score normalized to 1
- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions

## 源代码

- **上游仓库**: <https://github.com/jtesta/ssh-audit>
- **许可证**: MIT

## 发布

- **最新版本**: `v3.9.0` (2026-07-04)
- **最近提交**: 2026-12-24
- **Release 含资产**: 7 个

## 流行度

- **Star**: 4,405 · **Fork**: 255 · **开放 issue**: 309 · **贡献者**: 35

## 累计统计

- **发布数**: 14 · **已合并 PR**: 55 · **开放 PR**: 7 · **已关闭 issue**: 262 · **开放 issue**: 47 · **提交数**: 756

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-24 | 0 | 1 | 5 | 8 | 13 | 24 |
| last60d | 2026-10-25 | 0 | 1 | 6 | 10 | 13 | 28 |
| 90d | 2026-09-25 | 0 | 2 | 6 | 14 | 13 | 33 |
| last180d | 2026-06-27 | 1 | 3 | 6 | 17 | 21 | 42 |
| 360d | 2025-12-29 | 1 | 4 | 6 | 26 | 24 | 56 |
| last720d | 2025-01-03 | 1 | 5 | 6 | 40 | 34 | 73 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [jtesta_2020-2025.asc](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/jtesta_2020-2025.asc) | 3.8 KiB | `other` |
| [jtesta_2026-2029.asc](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/jtesta_2026-2029.asc) | 681 B | `other` |
| [jtesta_2026-2029.asc.sig](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/jtesta_2026-2029.asc.sig) | 566 B | `other` |
| [ssh-audit.exe](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/ssh-audit.exe) | 9.3 MiB | `other` |
| [ssh-audit.exe.sig](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/ssh-audit.exe.sig) | 119 B | `other` |
| [v3.9.0.tar.gz](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/v3.9.0.tar.gz) | 178.3 KiB | `native/unknown` |
| [v3.9.0.tar.gz.sig](https://github.com/jtesta/ssh-audit/releases/download/v3.9.0/v3.9.0.tar.gz.sig) | 119 B | `other` |

## 发行版状态

在 [repology.org](https://repology.org/project/ssh-audit) 上共有 **106** 个发行版报告此项目。**31** 个 ✅ 已是最新上游版本，**67** 个 ⚠️ 使用旧版本。

| 发行版 | 版本 | 状态 |
|--------|------|------|
| Debian unstable | `3.3.0` | ⚠️ outdated |
| Debian 14 | `3.3.0` | ⚠️ outdated |
| Debian 13 | `3.3.0` | ⚠️ outdated |
| Ubuntu 26.04 LTS | `3.3.0` | ⚠️ outdated |
| Ubuntu 24.04 LTS | `3.1.0` | ⚠️ outdated |
| Arch | `3.9.0` | ✅ latest |
| Homebrew | `3.9.0` | ✅ latest |
| Fedora rawhide | `3.9.0` | ✅ latest |
| Nix unstable | `3.9.0` | ✅ latest |
| Void | `3.9.0` | ✅ latest |
| Alpine edge | `3.9.0` | ✅ latest |
| openSUSE Tumbleweed | `3.9.0` | ✅ latest |

## 改进这些数据

ssh-audit 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `ssh-audit` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/ssh-audit.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261224.yml` · 2026-12-24T07:02:54Z._
