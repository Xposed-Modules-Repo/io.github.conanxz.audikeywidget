# AudiKeyWidget · 奥智联车控小部件

> 配合「奥智联」数字钥匙（`com.kdwl.audi`，2020 款奥迪 A4L）的 **LSPosed 模块**，不是独立 App。
> 需 root + LSPosed 激活，仅对奥智联生效。

**不打开 App，直接在桌面看车况、一键解锁 / 上锁 / 寻车。**

![四款小部件 · 真机截图](https://raw.githubusercontent.com/conanxz/AudiKeyWidget/main/docs/img/widgets_real.png)

模块寄生在奥智联自己的进程里，反射调用它原生层的蓝牙 SDK，不需重新登录、不抓包重放、不改系统。
蓝牙控车不依赖网络；蓝牙不可用时才走云端。

## 功能

| 组件 | 内容 |
|---|---|
| 4×2 小部件（浅 / 深） | 续航 / 油量 / 车外温度 / 电瓶电压 / 总里程 + 解锁、锁车、寻车、更多 |
| 2×2 小部件（浅 / 深） | 续航 + 油量 + 解锁 / 锁车 |
| 标题状态点 | 绿点 = 在线，灰点 = 离线 |
| 右上角徽章 | 实时操作结果，如 `解锁·蓝牙 成功 0.9s` |

指令决策链：蓝牙直连 → 模块自连 BLE → 云端兜底 → 蓝牙回执失败时网络补发。
进程被杀后点按钮会自动拉起奥智联并补发指令（冷启动竞态修复）。

## 安装

1. 安装本模块 APK（无图标，正常）
2. LSPosed 里启用模块，作用域勾选「奥智联」
3. 强制停止奥智联后重新打开
4. 长按桌面 → 小部件 → 添加「奥智联车控」四款之一

> 新包名 `io.github.conanxz.audikeywidget` 与旧版 `com.audikey.widget` 不兼容：需卸载旧版重装，小部件重新添加。

## 源码 / 反馈

[https://github.com/conanxz/AudiKeyWidget](https://github.com/conanxz/AudiKeyWidget)

个人自用项目，与奥智联官方无关。
