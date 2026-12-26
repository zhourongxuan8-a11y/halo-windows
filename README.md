# halo. · Windows 个人桌面中心

把时间、待办、灵感收藏和创作者数据放在同一个 Windows 托盘应用里。Halo 采用本地存档，无需登录。

## 下载

[下载 Halo 2.2.0 安装包（Windows 11 x64）](https://github.com/zhourongxuan8-a11y/halo-windows/releases/download/v2.2.0/Halo-Setup-2.2.0-x64.exe)

[查看发布说明与 SHA-256 校验值](https://github.com/zhourongxuan8-a11y/halo-windows/releases/latest)

运行安装程序后，从 Windows 开始菜单打开 Halo。安装包未做 Windows 代码签名。若系统缺少运行时，可先安装 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。从旧版升级前，请先从托盘退出旧版。Halo 会继续读取同一份本地存档。

## 2.2 一键更新

在设置顶部点击 **自动更新**。Halo 会从 GitHub 检查最新稳定版，下载并校验安装包，保存数据后自动安装和重启。下载时如果切换到其他页面编辑，请保存后回到设置，点击「安装并重启」。

从 2.0 或 2.1 升级时，请先手动安装一次 2.2.0。今后的应用内更新会验证 SHA-256 和发布签名。

## 2.0 新增的工具

| 模块 | 用法 |
| --- | --- |
| 灵感收件箱 | 复制链接，按 **Ctrl + Shift + I**，回车收藏。首页按设定周期推荐最多三条吃灰灵感。 |
| 客户雷达 | 输入名字后回车建档。点「已联系」更新跟进日期，支持专属间隔、跟进动态、延后及免打扰时段。 |
| 白噪音 | 森林、海洋、城市、雨声、咖啡馆和篝火。支持离线循环、淡入淡出、托盘控制和番茄钟联动。 |
| 延购 | 按 **Ctrl + Shift + J**，输入名称和价格开始冷静期。到期复评时可更新价格和欲望强度，并查看假设收益与复利投影。 |
| 创作者数据 | 手动记录 12 个预置平台的粉丝和互动快照，可增删平台、导入历史 CSV、分析趋势与平台分布。 |

五个模块的数据可在「设置 → 本地备份」导出为 JSON。创作者数据可另存为 CSV。环境音为原创合成素材，按 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) 提供。
