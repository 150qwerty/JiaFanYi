# 安装与排错

[返回项目首页](../README.md) · [使用教程](guide.md)

## 运行条件

- Windows 10 或 11，x64 处理器。建议至少 8 GB 内存。
- 下载约 1.13 GiB，解压约 1.26 GiB。建议预留至少 4 GB 可用空间，并为导出文件和翻译记录另留空间。
- 显卡支持 Vulkan 时可以直接使用硬件加速。支持 CUDA 的 NVIDIA 显卡可在软件内选装匹配的组件。没有可用显卡时使用 CPU。
- 使用 Microsoft Edge WebView2 Runtime 和 Microsoft Visual C++ x64 运行库。如系统已经具备，可直接试运行。

## 下载与启动

1. 打开 [最新发行版](https://github.com/150qwerty/JiaFanYi/releases/latest)，展开 **Assets**，下载 **JiaFanYi-v1.1-Windows-x64.zip**。GitHub 自动生成的两个 Source code 压缩包不含程序。
2. 右键 ZIP，选择 **全部解压**，指定一个可写目录，例如 `D:\Apps`。请勿直接在压缩包预览中运行。
3. 进入解压后的「嘉翻页 V1.1」目录，保证下面的文件在一起。双击 **嘉翻页.exe**。需要桌面入口时，请创建快捷方式。
4. 第一次使用建议选择一个输出文件夹，试译一页可选中文字的 PDF。首次加载本地模型需要等待。

```text
嘉翻页 V1.1/
├── 嘉翻页.exe
├── 使用说明.txt
├── WebView2Loader.dll
├── Microsoft.Web.WebView2.Core.dll
├── Microsoft.Web.WebView2.WinForms.dll
└── app/
    ├── build/       界面、字体和 PDF 处理环境
    ├── runtime/     本地模型及推理程序
    ├── layout.py
    └── server.mjs
```

### 可选的完整性校验

发行页的 `SHA256SUMS.txt` 提供下载校验值。在下载目录执行以下 PowerShell 命令，将输出与校验文件中的记录对照。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\JiaFanYi-v1.1-Windows-x64.zip
```


## 选装 CUDA 加速

在首页展开「显卡与加速信息」查看检测结果，点击「下载 CUDA」查看推荐版本和下载大小。匹配的本机运行库可复用。使用过旧版嘉翻页时，也可检查同级 V1.0 目录里的组件。详情见[本地加速教程](guide.md#本地加速与-cuda-组件)。

## 排查问题

| 现象 | 建议操作 |
| --- | --- |
| 找不到界面组件、打开白屏 | 确认已完整解压，检查根目录三个 DLL，安装 [WebView2 Evergreen Runtime x64](https://developer.microsoft.com/microsoft-edge/webview2/)。 |
| 缺少 MSVCP140.dll、VCRUNTIME140.dll 或模型启动失败 | 安装微软提供的 [Visual C++ x64 运行库](https://aka.ms/vc14/vc_redist.x64.exe)，重启程序。 |
| 提示本地服务启动失败 | 关闭重复启动的程序，确认本机回环地址 127.0.0.1 的 18732 端口空闲。无需开放公网端口。 |
| Windows 提示未知发布者 | 当前程序没有商业代码签名。请先核实来源和校验值，不确定时停止运行。 |
| 页面没有译文 | 检查原文能否复制、是否有限制或密码，再用一页普通文字 PDF 试译。 |
| 自动导出失败 | 检查目标目录是否存在、当前用户能否写入、磁盘空间是否足够。关闭占用输出文件的阅读器后，从翻译记录重新导出。 |

## 更新、换机和卸载

先退出正在运行的版本，再将新版解压到新目录后启动。两个版本共用本地端口和本机记录目录。翻译记录等本机数据保存在 `%LOCALAPPDATA%\YiyePDF`，换电脑时不会自动迁移。换机或清理数据前请先导出重要译文。移除程序文件夹后，本机记录仍可能保留。
