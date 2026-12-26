# safe-cc

safe-cc 是一款面向 Claude 的本地隔离工作台：它在你自己的电脑上运行一个轻量的 Debian 13 虚拟环境，把 Claude Code、Claude Desktop 以及它们用到的终端、浏览器和编辑器都放进这个环境里，再通过一层受控的桥接，让 Claude 按你的授权使用本机能力。

本仓库是 safe-cc 的**发行仓库**：提供各版本的安装包、校验文件与版本说明，同时是应用内自动更新的更新源。

## 它解决什么问题

- **运行面收敛**：Claude 本身是安全的，但承载它的运行外壳——终端、浏览器、桌面客户端，以及它们接触到的网页、邮件与环境信号——并不总是安全的。safe-cc 把这些程序统一放进隔离环境运行，主机只暴露经过授权的接口。
- **网络与指纹隔离**：环境内的全部流量由 safe-cc 内置的代理核心接管，时区、语言等指纹可随代理出口自动同步，环境网络与主机网络互不干扰。
- **受控的本机能力**：通过标准 MCP 插件，Claude 可以在你的确认下读写指定目录、打开链接、调用本机工具。每一次越出环境的调用都有明确的权限边界，比直接开放 SSH 更可控。
- **本地、轻量、可检查**：数据留在本机，不需要云端服务器；内置的网络与隔离检查会在关键项失败时暂停环境外网，并给出可操作的修复建议。

## 主要功能

- **统一工作台**：终端、浏览器、代码编辑器与官方 Claude Desktop 汇集在一个桌面窗口，项目按需共享到环境中。
- **环境管理**：一键创建、启动、停止和重建 Debian 13 环境；环境工具与组件可独立更新；支持迁移存储位置、导出诊断包。
- **主机命令行**：安装后在任意目录使用 `sfcc`——`sfcc up` 打开或唤回工作台，`sfcc claude` 在当前项目目录启动 Claude Code，`sfcc login` 登录账号，`sfcc doctor` 排查环境问题，`sfcc update` 升级应用。
- **账号与项目**：多账号管理、项目分组与固定；环境内的浏览器登录态与配置在重启后保留。
- **网络与隔离检查**：启动前核对代理出口、DNS、时区与语言等检查项，关键检查失败或证据不完整时暂停外网。
- **机器绑定授权**：每个安装实例需要与本机硬件绑定的授权码才能使用。

## 下载

<!-- DOWNLOAD_TABLE -->
| 版本 | 平台 | 文件 | SHA-256 |
| --- | --- | --- | --- |
| [1.3.0](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.3.0) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.3.0-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.3.0/safe-cc-1.3.0-windows-amd64-setup.exe) | 486 MB | `d393c334a11d4b8a8c1787ddfbd4e6c516b70f1994f2c8c9788a318164f90bed` |
| [1.2.1](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.2.1) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.2.1-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.2.1/safe-cc-1.2.1-windows-amd64-setup.exe) | 486 MB | `089c41ed2f70d52a7179e2401842829591ef955337aa5db26f28f9154d981429` |
| [1.2.0](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.2.0) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.2.0-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.2.0/safe-cc-1.2.0-windows-amd64-setup.exe) | 486 MB | `af92ea81a2dec7534aa454fbb6dd00a628a921c84398dbfbc3729556f3df32d9` |
| [1.1.1](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.1.1) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.1.1-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.1.1/safe-cc-1.1.1-windows-amd64-setup.exe) | 486 MB | `1d287ff4a912b6094405af3b1e3845334502abb3c0c9c31e211fc8e9c04f9ea2` |
| [1.1.0](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.1.0) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.1.0-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.1.0/safe-cc-1.1.0-windows-amd64-setup.exe) | 517 MB | `30fbd6144aaec983d1ce4c76b751f3909bdf64ed2c405b6150258388c14c9540` |
| [1.0.6](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.6) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.6-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.6/safe-cc-1.0.6-windows-amd64-setup.exe) | 518 MB | `577c06bf1e208ac7142c54215a7dc45d33c944ca14f11a6094768c889af30b4a` |
| [1.0.5](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.5) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.5-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.5/safe-cc-1.0.5-windows-amd64-setup.exe) | 487 MB | `c3e9b92a047e6d24ba2c577cfa9a6446fa77c75efa2407bb3c303ead014afc3e` |
| [1.0.4](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.4) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.4-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.4/safe-cc-1.0.4-windows-amd64-setup.exe) | 487 MB | `bb0e8e26d9fa40cb9dcece507b706883a9857b47ddc7970bc8eecd43bf5043ea` |
| [1.0.3](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.3) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.3-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.3/safe-cc-1.0.3-windows-amd64-setup.exe) | 454 MB | `d4b747a37510f537aaf2e8e22d92258c3a8f9fa8652b431601138038e1d26833` |
| [1.0.2](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.2) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.2-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.2/safe-cc-1.0.2-windows-amd64-setup.exe) | 454 MB | `eb86a7ef6ee61ee92118fd158f3a16b272192c02980fc7adf20402c150d8eac7` |
| [1.0.1](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.1) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.1-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.1/safe-cc-1.0.1-windows-amd64-setup.exe) | 454 MB | `b8b5ece8d35126c7eabdffe31a75b453877e760367b4962cd4956c7bb1c1b6a2` |
| [1.0.0](https://github.com/glimmer-777/safe-cc-release/releases/tag/v1.0.0) | Windows 10 22H2 / 11 x64 | [`safe-cc-1.0.0-windows-amd64-setup.exe`](https://github.com/glimmer-777/safe-cc-release/releases/download/v1.0.0/safe-cc-1.0.0-windows-amd64-setup.exe) | 454 MB | `27cf4e88d04db5c3fb1b4f0715837bd7669a9242aa62fd2896a53c6683b07413` |

每个版本的校验值同时收录在对应 Release 的 `SHA256SUMS` 文件中。

## 安装

### Windows

1. 从上表下载 `safe-cc-<版本>-windows-amd64-setup.exe`，按下文核对 SHA-256。
2. 双击运行安装器。安装包未做 Authenticode 签名，Windows SmartScreen 可能提示“未知发布者”：点“更多信息”，再点“仍要运行”。
3. 从开始菜单打开 safe-cc，按向导导入自己的网络代理、创建隔离环境。

安装目录、配置目录（`%USERPROFILE%\.safe-cc`）与环境存储位置分别管理，卸载时默认保留用户数据。

### macOS 与 Linux

当前仅提供 Windows 安装包。macOS 与 Linux 版本将在后续发布中提供。

## 授权

safe-cc 按机器授权。首次启动进入授权页，页面会显示本机的机器码（可一键复制，复制失败也可手动抄录）；把机器码提供给软件提供方，取得对应的授权码后填入即可激活。授权码与机器绑定，分为永久授权与限时授权两种。`sfcc license status` 可随时查看当前授权状态。

## 升级与自动更新

- **应用内自动更新**：工作台定期在后台检查本仓库。发现新版本后，右下角与侧栏会出现更新按钮：点击下载，下载完成后再次点击，工作台会停止本机环境、交给安装程序静默覆盖安装，然后重新启动。账户、项目、配置与环境磁盘全部保留。
- **命令行升级**：`sfcc update --check` 查看是否有新版；`sfcc update` 下载、校验并确认安装。
- **手动升级**：下载新版安装包，核对 SHA-256，先保存工作、停止环境并退出 safe-cc，再运行安装器并沿用原安装目录。

更新程序只安装与本仓库公布的 SHA-256 一致、且产品名与版本号匹配的安装包；安装包在下载后、安装前会再次校验。

## 校验 SHA-256

PowerShell：

```powershell
Get-FileHash .\safe-cc-<版本>-windows-amd64-setup.exe -Algorithm SHA256
```

输出的哈希值应与上表或 Release 中 `SHA256SUMS` 的对应行完全一致。

## 系统要求

- Windows 10 22H2 或 Windows 11，x64；不支持 Windows ARM64 与 32 位系统。
- BIOS/UEFI 已启用处理器虚拟化；Windows 已启用“Windows 虚拟机监控程序平台”（启用时需要一次管理员授权，日常运行使用普通用户权限）。
- Debian 13 基础镜像约 320 MiB；虚拟磁盘上限 24 GiB、按实际写入增长。请为镜像、虚拟磁盘、项目产物与更新备份留足空间。
- 一个可用的网络代理（用于创建环境和后续联网）。

## 第三方组件与源码

安装包内置 Mihomo（GPL-3.0）网络核心与 QEMU 虚拟化组件。每个 Release 随附这些组件对应版本的完整源码，满足相应许可证的分发要求。

## 许可

safe-cc 以 MIT 许可证发布，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。内置第三方组件的许可证全文见 [THIRD_PARTY_LICENSES](THIRD_PARTY_LICENSES)。
