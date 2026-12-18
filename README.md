# ReelCue 桌面版 · Windows

给视频配乐，保留对白，随时对比不同版本。这里提供 Windows 客户端的安装包、更新校验文件和使用说明。

## 安装

1. 在 [最新正式版](https://github.com/ljiulong/ReelCue-Windows/releases/latest) 下载文件名以 `ReelCue-Setup-` 开头、以 `-win-x64.exe` 结尾的安装包。
2. 双击安装。适用于 Windows 10 或 Windows 11 的 64 位电脑，建议安装最新系统补丁和 NVIDIA 显卡驱动。没有可用的硬件加速时自动使用 CPU。
3. 启动后拖入视频，选择「开始配乐」。首次创作需要在助手设置中连接一个已安装、已登录的受支持助手，相关服务可能单独计费。应用不附带账号或订阅。

安装包自带媒体处理和本地声音分析组件。项目存放在你保存的位置。卸载不会主动清除项目和个人设置。

## 更新与校验

打开「设置 → 应用更新」检查新版本。应用会验证发布清单的数字签名以及安装包大小和 SHA-256。保存项目、等待当前任务完成后，选择「重启并安装」。公开下载无需登录 GitHub。

如需手动校验，可在下载目录打开 PowerShell，运行 `Get-FileHash .\ReelCue-Setup-*-win-x64.exe -Algorithm SHA256`，与同一版本的 `SHA256SUMS.txt` 比对。首版安装包未使用 Microsoft Authenticode 证书签名，Windows 可能提示未知发布者。请核对来源和校验值，遇到异常请停止安装。

[所有版本与更新说明](https://github.com/ljiulong/ReelCue-Windows/releases)
