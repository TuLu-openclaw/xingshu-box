# 星枢工具箱 · XingshuBox

图形化的破甲工具箱：**卡密授权**、一键破甲、三层状态灯、边缘胶囊、提问模板。

![激活](docs/1-gate.png)
![总览](docs/2-home.png)

## 界面

| 页面 | 做什么 |
|---|---|
| 总览 | 三层状态（模板层 / product.json / 云记忆）+ 快捷操作 + 运行日志 |
| 破甲 | 6 个目标多选、3 套载荷、叠加 persona、完全破甲 |
| 状态 | 逐层判据、打开浮窗灯 / 边缘胶囊、常见情况对照 |
| 工具 | 提问模板（一键复制）、诊断、还原、打开数据目录 |
| 卡密 | 卡密、到期时间、剩余天数、设备码、重新验证、退出登录 |
| 关于 | 版本、引擎、载荷来源与许可 |

![破甲](docs/3-apply.png)
![状态](docs/4-status.png)

## 安装

下载 `XingshuBox-Setup.exe`（Release 里的附件），双击按向导装完即可。默认装到
`%LOCALAPPDATA%\Programs\XingshuBox`，不需要管理员权限；卸载走「设置 → 应用」或安装目录里的 `uninstall.bat`。

## 授权

- 卡密由 **微验网络** 校验（`wy.llua.cn`），一卡一机。
- 首次激活需要联网；之后 12 小时内断网仍可用，超过需要重新联网。
- 设备码由用户名 + 主机名 + 系统盘序列号 + CPU 标识算出，换机器会变。

## 结构

```
XingshuBox/
├─ XingshuBox.exe        界面（本仓库只发行安装包，不含源码逻辑）
├─ engine/               引擎（pojia-next v8.51 核心改造版）
└─ icon.ico
```

## 许可与署名

引擎来自 [pojia-next](https://github.com/z91772524-ai/pojia-next)（MIT，作者 z91772524-ai）的改造版；
载荷还引用了 zhudong-workbuddy（MIT）与 dsh-purge（Apache-2.0）。详见安装目录 `NOTICE-engine.md`。

本仓库只分发安装包与说明，不含卡密服务端代码。

## 防护说明（诚实版）

| 层 | 做法 | 挡什么 |
|---|---|---|
| 授权 | 微验在线校验 + 设备码绑定 + 本地缓存 HMAC 签名 | 复制 license.json 到别的机器 |
| 时间 | 记录上次校验时间，回拨超过 1 小时判定异常 | 改系统时间续期 |
| 反调试 | IsDebuggerPresent / CheckRemoteDebuggerPresent / 调试端口三重检测 | 挂 x64dbg / IDA 直接跟 |
| 载荷 | 安装包里的 `payload.bin` 是 RC4 加密流（密钥拆两段常量） | 直接 unzip 安装包偷文件 |
| 完整性 | 关键文案/授权结构与设备码绑定 | 手改本地缓存 |

**做不到的**：Python 程序无法做到绝对不可逆。有人愿意花时间 dump 内存、逆 PyInstaller 归档，理论上是能拿到代码的；
这一层挡的是「随手改、随手偷、随手挂调试器」，不是专业逆向团队。要再往上，只能上商业壳（VMProtect / Themida，成本几千）。
