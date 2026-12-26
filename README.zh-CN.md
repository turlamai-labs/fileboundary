# FileBoundary

把被企业透明加密（minifilter DLP 驱动）锁住的存量文件还原成明文：识别哪些文件被加密、用密钥材料离线解密、逐文件校验还原结果与原文一致。本地优先，提供原生桌面界面及面向 Agent 的 CLI。

[发布页](https://github.com/turlamai-labs/fileboundary/releases) · [Windows CI](https://github.com/turlamai-labs/fileboundary/actions/workflows/windows-core.yml) · Windows 10/11 x64

[English](README.md) · **简体中文**

## 快速开始

[中文使用指南](docs/USER-GUIDE.zh-CN.md) · [English user guide](docs/USER-GUIDE.md)

仅在自己拥有并管理的系统上使用。保留原始文件。识别文件签名、或经加密客户端导出复制，都不等于还原成功；只有与已知明文原件逐字节比对通过才算。

## 核心功能

- 只读清点，告诉你哪些文件被加密、由哪个过滤驱动加密。
- Windows 过滤驱动诊断，明确报告不完整结果及权限限制。
- 用密钥材料（pad 文件）离线解密，把明文写到指定目录。
- 每个还原文件与已知明文原件逐字节比对，并出具证据报告。
- 版本化 JSON CLI 与本地 Windows GUI。
- 版本检查及签名更新基础设施，实际发布状态见相关文档。

## 安装

MSI 是主要安装方式，随每个带 tag 的版本发布，同时提供便携 zip 与源码包，校验值见 `SHA256SUMS.txt`。可在[产品页](https://fileboundary.jrtx.site/)下载最新版本——安装包经 `dl.jrtx.site` 中转，无法访问时回退到[发布页](https://github.com/turlamai-labs/fileboundary/releases)，发布说明与 `SHA256SUMS.txt` 也在那里。CLI 目前从源码运行。MSI 尚无 Authenticode 签名，首次运行时 Windows SmartScreen 会提示；运行前请用 `SHA256SUMS.txt` 核对下载文件。参阅 [Windows QA](docs/windows-qa.zh-CN.md) 与 [安装发布策略](docs/decisions/ADR-0010-windows-msi-install-face.md)。

## 面向 agent 的命令行

引擎的核心用例不开桌面窗口也能调用。在源码目录中用 Racket CS 9.3 运行 CLI；每次调用只输出一份 JSON，退出码 `0` 表示成功，`1` 表示结果不完整，`2` 表示用法错误，`3` 表示运行错误。完整契约见 [docs/cli-contract.md](docs/cli-contract.md)。

```bash
racket src/cli.rkt version
racket src/cli.rkt scan "C:\Encrypted" --max-files 500
racket src/cli.rkt doctor
racket src/cli.rkt verify --original "C:\Encrypted\document.pdf" --exported "D:\ApprovedExports\document.pdf"
racket src/cli.rkt decrypt --in "C:\Encrypted\doc.docx" --out "D:\Recovered\doc.docx" --pad D:\keys\pad.json
```

安装包与便携包目前只带桌面程序，CLI 尚未打包成可执行入口。

## 产品设计

[设计规范](design/DESIGN.md) · [原型源码](design/index.html) · [官网源码](site/index.html)

浏览器原型仅使用合成数据，不运行原生引擎。

## 架构

Racket 引擎由 CLI 与 Rivet / WinUI 3 桌面宿主共享。参阅[架构](docs/architecture.md)、[CLI 契约](docs/cli-contract.md)及 [GUI 开发](docs/gui-development.md)。

## 文档

[安全](docs/security.md) · [授权恢复](docs/authorized-recovery.md) · [测试](docs/testing.md) · [开发](docs/development.md) · [架构决策](docs/decisions/) · [历史发布与工程记录](docs/product-history.zh-CN.md)

## 开发

遵循 [AGENTS.md](AGENTS.md)。通过 PR 与 CI 提交变更；Windows 实机交互验收是独立发布门禁。

## 许可证

专有软件。在自己拥有并管理的机器上个人免费使用。解密使用你提供的密钥材料。再分发、转售与商业使用需书面许可，源码不授予复用许可。
