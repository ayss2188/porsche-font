<a id="top"></a>

<div align="center">

# 保时捷字体模块

**718 素装 · 911 经典 · GT3 烈焰**  
三套配色内置，刷入即用；自带挂载，不写系统分区。

Magisk · KernelSU · SukiSU · APatch 通用  
Google 兼容 · FontBridge Hook · 应用字体适配 · 在线更新

<a href="README.md"><img src="https://img.shields.io/badge/简体中文-当前-dc2626?style=flat-square" alt="简体中文"></a>
<a href="README_en.md"><img src="https://img.shields.io/badge/English-Read-111827?style=flat-square" alt="English"></a>

<br><br>

<a href="https://github.com/ayss2188/porsche-font/releases/latest"><img src="https://img.shields.io/github/v/release/ayss2188/porsche-font?style=flat-square&label=Release&color=dc2626&logo=github&logoColor=white" alt="Release"></a>
<a href="https://github.com/ayss2188/porsche-font/stargazers"><img src="https://img.shields.io/github/stars/ayss2188/porsche-font?style=flat-square&label=Stars&color=0ea5e9&logo=github&logoColor=white" alt="Stars"></a>
<a href="https://github.com/ayss2188/porsche-font/releases"><img src="https://img.shields.io/github/downloads/ayss2188/porsche-font/total?style=flat-square&label=Downloads&color=22c55e&logo=github&logoColor=white" alt="Downloads"></a>
<img src="https://img.shields.io/badge/Magisk%20%7C%20KernelSU%20%7C%20APatch-✓-22c55e?style=flat-square&logo=android&logoColor=white" alt="Platform">
<img src="https://img.shields.io/badge/%E5%86%85%E7%BD%AE%20fonts--v9-64%2C780%20%E5%AD%97%E5%BD%A2-dc2626?style=flat-square" alt="Fonts">
<img src="https://img.shields.io/badge/FontBridge%20Hook-LSPosed-0ea5e9?style=flat-square" alt="Hook">

<br><br>

<a href="#colors"><img src="https://img.shields.io/badge/🎨_三套配色-0f172a?style=for-the-badge" alt="三套配色"></a>
<a href="#quickstart"><img src="https://img.shields.io/badge/🚀_快速开始-0f172a?style=for-the-badge" alt="快速开始"></a>
<a href="#core"><img src="https://img.shields.io/badge/🧩_核心机制-0f172a?style=for-the-badge" alt="核心机制"></a>
<a href="#packages"><img src="https://img.shields.io/badge/📦_完整包_/_lite-0f172a?style=for-the-badge" alt="完整包 / lite"></a>
<a href="#lite"><img src="https://img.shields.io/badge/⚡_Lite_更新包-0f172a?style=for-the-badge" alt="Lite 更新包"></a>
<a href="#compatibility"><img src="https://img.shields.io/badge/📱_兼容性-0f172a?style=for-the-badge" alt="兼容性"></a>
<a href="#mainproject"><img src="https://img.shields.io/badge/🧭_主项目-0f172a?style=for-the-badge" alt="主项目"></a>
<a href="#faq"><img src="https://img.shields.io/badge/❓_常见问题-0f172a?style=for-the-badge" alt="常见问题"></a>
<a href="#donate"><img src="https://img.shields.io/badge/❤️_支持-0f172a?style=for-the-badge" alt="支持"></a>
<a href="#download"><img src="https://img.shields.io/badge/⬇️_下载-0f172a?style=for-the-badge" alt="下载"></a>

</div>

---

> [!TIP]
> 这是「装完就用」的保时捷字体模块：字体和配色都在包里，不需要自己找字体。  
> 想导入自己的字体，请用主项目 [自定义字体切换模块](https://github.com/ayss2188/custom-font-switcher)。  
> **主项目和保时捷子项目不能同时安装。**

<a id="colors"></a>

## 🎨 三套配色

| 配色 | 视觉重点 | 适合 |
|---|---|---|
| 🤍 **718 素装版** | 纯换字形，标点与符号颜色跟随系统 | 喜欢干净、低调 |
| ❤️ **911 经典版** | 只把时间冒号染成 Guards Red `#D5001C` | 一眼认出保时捷 |
| 🔥 **GT3 赛道版** | 冒号 + `@ ! ？ ！ … ★` 等强调标点一起染色 | 视觉冲击最强 |

三套共用同一套可变字体骨架，区别只在**数字、冒号和强调标点**的染色程度。  
字体本身是真实可变字体（`wght` 150–700），不是拿粗体细体复制凑字重。

<p align="center">
<img src="docs/assets/01-profiles.jpg" alt="718 / 911 / GT3 三套配色" width="100%">
<img src="docs/assets/02-color-symbols.png" alt="颜色符号具体" width="100%">
</p>

> 刷入时用音量键选：**[下]** 循环切换，**[上]** 确认。  
> 单配色包自动选中，不弹菜单。

<a id="quickstart"></a>

## 🚀 快速开始

### 1. 刷前准备

```text
先停用其他字体模块
KSU / APatch 建议关闭「默认卸载模块」
Magisk 先装 KsuWebUI / WebUI X
主项目和保时捷子项目不能同时装
```

<details>
<summary><b>展开：KSU 关闭「默认卸载模块」</b></summary>

<br>

<img src="docs/assets/18-ksu-settings.jpg" alt="关闭默认卸载模块" width="100%">

</details>

### 2. KernelSU / SukiSU / APatch

```text
管理器 → 模块 → 从存储安装
→ 选中 porsche-font-*.zip
→ 音量键选配色
→ 刷入完成 → 重启
→ 回到模块列表打开 WebUI
```

### 3. Magisk

```text
Magisk → 模块 → 从本地安装
→ 选中 zip
→ 音量键选配色
→ 刷入完成 → 重启
→ 模块卡片「操作」按钮 → 打开配色界面
```

<p align="center">
<img src="docs/assets/17-magisk-op.jpg" alt="Magisk 操作按钮" width="70%">
</p>

### 4. 小米 / 澎湃用户：刷完做一次

刷完后如果部分界面没变：

```text
设置 → 系统个性化 → 字体
→ 手动切换到「小米兰亭Pro」
```

这一步不是模块没生效。系统默认字体没有字重轴，切换一次后才会重新加载整套字体链路。

<details>
<summary><b>展开：小米字体切换截图</b></summary>

<br>

<img src="docs/assets/19-xiaomi-font.jpg" alt="切换到小米兰亭Pro" width="100%">

</details>

### 5. WebUI

```text
当前实际生效
待生效（下次重启后）
已替换槽位 / 实际挂载
实际生效（逐个核对）
```

切换配色不会立刻生效，重启后才会更新实际挂载。

<a id="core"></a>

## 🧩 核心机制

### 1. 字体怎么进系统：动态生成 + 硬链接

保时捷可变字体单文件 40MB+，不可能给每个系统、每个槽位打包一份。

模块的做法：

```text
Zip 里只放一份核心字体 + 槽位清单
→ 刷入时识别当前系统
→ 在手机本地硬链接出该系统需要的全部目标文件
→ 所有槽位共享同一份数据块
```

结果：

- 下载体积只有 20–83MB（取决于配色数量）；
- 一个槽位和一百个槽位占用空间完全一样；
- 覆盖安装只替换模块代码，配色选择和在用字体保留；
- 只有卸载才连字体库一起清掉。

<p align="center">
<img src="docs/assets/06-hardlink.png" alt="硬链接与体积控制" width="88%">
</p>

### 2. 自带挂载：bind mount

```text
字体库文件
→ 绑定挂载到真实字体槽
→ 系统读取 /system/fonts/xxx.ttf 时读到字体库文件
→ 物理分区一个字节都不改
```

特点：

- 挂载后立即 `remount,bind,ro`；
- 所有槽位共用一份文件；
- 重启自动还原；
- 自带 `skip_mount`；
- 覆盖 `my_product`、`mi_ext`、`oplus_product`、`vivo`、`prism` 等厂商分区。

<p align="center">
<img src="docs/assets/03-mount-modes.png" alt="自带挂载 / 元模块挂载" width="88%">
</p>

个别应用对挂载环境敏感（例如吉利银河），可以切「元模块挂载」：

```text
安装并启用 Hybrid Mount
→ 模块 UI 选元模块挂载
→ 重新应用当前配色
→ 重启
→ 看实际挂载 / 混合挂载
```

<p align="center">
<img src="docs/assets/04-mount-toggle.jpg" alt="自带挂载开关" width="88%">
<img src="docs/assets/05-hybrid-mount.jpg" alt="Hybrid Mount 已启用" width="88%">
</p>

### 3. 槽位发现：不假设一切都在 /system/fonts

固定清单会漏槽或乱铺。模块会：

```text
读取 fonts.xml 等主文字族
+ 内置 HyperOS / ColorOS / OriginOS / Flyme / AOSP 已验证清单
+ 厂商命名规则
+ 扫描 20 多个字体目录
+ 自动发现未知厂商分区
```

最后只保留**真实存在的文件**。

默认保留：

```text
日韩 / Emoji / 符号 / 衬线 / 等宽 / 时钟 / 展示 / 斜体
```

想全换，到「替换范围（高级）」关闭对应开关。

<p align="center">
<img src="docs/assets/07-slot-discovery.png" alt="槽位发现" width="88%">
</p>

### 4. 切换是原子的

```text
生成 → 校验 → 提交
```

任何一步失败：

```text
保留旧字体
明确提示原因
不会留下半套文件
```

字体统一设置 `644` 权限和 SELinux `system_file` 上下文。

<p align="center">
<img src="docs/assets/08-atomic.png" alt="原子切换" width="88%">
</p>

### 5. 实际生效是「实测」的

不是界面显示切换了就算成功：

- 自带挂载：比对设备号 + inode；
- manager 模式：逐文件大小比对；
- 「实际生效」显示真正替换的比例；
- 「实际挂载」写清成功 / 失败 / 已就位 / 跳过；
- 本次开机没有新挂载动作时，显示「本次开机未改动（已就位 N）」。

<p align="center">
<img src="docs/assets/09-inode.png" alt="按 inode 逐个核对" width="88%">
</p>

### 6. 开机保护

选完配色后的第一次重启最危险。

```text
写 .booting 哨兵
→ 下次开机还在？
→ 自动撤销字体、清空映射
→ 恢复「无字体」
→ 留下 rescued 标记
```

只有选过配色才看守，平时零开销。  
极端情况可能还要再重启一次。

### 7. Google 字体兼容 + FontBridge Hook

普通模块只能换系统槽位。  
Chrome、Gmail、Play 商店会通过 GMS `FontsProvider` 或应用内缓存把字体换回默认。

三层配合：

```text
普通模块 → 系统字体槽位
Google 兼容 → GMS FontsProvider / 缓存
FontBridge Hook → 应用进程内接管 Typeface 读取
```

Hook 接管：

```text
Typeface.create
Typeface.Builder
FontsContract
ContentResolver.query
Resources.getFont
WebView CSS
```

<p align="center">
<img src="docs/assets/10-google.png" alt="Google 三层兼容" width="88%">
</p>

LSPosed 作用域：

```text
Play 商店
Google Play 服务
需要适配的第三方 App
```

<p align="center">
<img src="docs/assets/11-lsposed.jpg" alt="LSPosed 作用域" width="70%">
</p>

限制：

- Play 商店依赖 Hook + LSPosed；
- Gemini 等可能异常，关闭兼容并重启；
- Flutter / native 自绘字体不在范围；
- 工作资料 / 分身用户可能不生效。

### 8. 应用字体适配

分类固定：

```text
官方 / 社区 / 本地 / 未适配
```

- **官方**：只收建议，不能被社区覆盖；
- **社区**：认同 / 纠正 / 投票，一设备一票；
- **本地**：可删除配置，不删应用；
- 上传成功自动迁到社区，失败保持本地；
- 图标 160×160 PNG 本地缓存，按可见行加载。

<p align="center">
<img src="docs/assets/12-adaptation.png" alt="应用字体适配" width="88%">
</p>

### 9. 锁屏时钟字体

时钟由字体工具箱生成，模块负责挂载、待生效和清理。

- 只裁剪 `0-9` 和 `:`；
- 保留原 family、UPEM、字宽和垂直度量；
- 按目标数字包围盒缩放并居中；
- 支持 AndroidClock、MiClock、MiClockMono、MitypeClock 等；
- 首次生成慢，完成后复用；
- ColorOS 默认保留时钟字体，红魔 / 努比亚可跟随。

<p align="center">
<img src="docs/assets/16-clock.png" alt="时钟字体" width="88%">
</p>

### 10. 服务端：国内优先，海外兜底

核心字体功能全部本地。联网只用于：

```text
检查更新 / 下载
社区同步 / 上传 / 投票 / 建议
诊断报告
```

国内优先：

```text
阿里云 OSS：模块镜像、manifest
阿里云函数计算：诊断报告接收
社区服务：上传、投票、建议
```

海外兜底：

```text
Cloudflare Worker / D1：社区接口
Cloudflare R2：备用报告上传
GitHub：源码 / Release
```

<p align="center">
<img src="docs/assets/15-server.png" alt="服务端架构" width="88%">
</p>

<a id="packages"></a>

## 📦 完整包 / lite

<p align="center">
<img src="docs/assets/14-full-lite.png" alt="完整包 / lite" width="88%">
</p>

| 包 | 用途 | 体积 |
|---|---|---:|
| **完整包** | 首次安装 / 从 4.5.x 升级 | 约 30–87MB |
| **lite** | 已装 4.6.0+ 的模块代码更新 | 约 1.1MB |

规则：

```text
四个变体只装一个
完整包内置字体包 v1.2
lite 只更新模块代码，不覆盖字体包
```

- 新用户 / 从 4.5.x 升级：必须用完整包；
- 已装 4.6.0+：可以用 lite 省流量；
- 多装会被自动标记为重启后卸载。

**字体包 v1.2**：

```text
字体素材 fonts-v9
64,780 字形
不再收录 Emoji 字符
系统可正常回退彩色 Emoji
```

字体包独立于模块版本，可以单独更新 / 回滚。

<a id="lite"></a>

### ⚡ Lite 更新包（新仓库）

Lite 是**已安装用户**的 OTA 更新包，不是完整包。

```text
新用户 / 首次安装：不能用 lite，必须用完整包
已装 4.6.0+：可以用 lite，只更新模块代码
体积：约 1.1MB
```

仓库：

[porsche-font-lite](https://github.com/ayss2188/porsche-font-lite)

| Lite 包 | 下载 |
|---|---|
| 三合一 | [porsche-font-multi-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-multi-v4.7.3-lite.zip) |
| 718 | [porsche-font-718-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-718-v4.7.3-lite.zip) |
| 911 | [porsche-font-911-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-911-v4.7.3-lite.zip) |
| GT3 | [porsche-font-gt3-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-gt3-v4.7.3-lite.zip) |

Lite 不覆盖字体包，不带走内置字体。  
完整包和 Lite 用同一模块 ID，走同一更新通道。

<a id="mainproject"></a>

## 🧭 另一个项目：自定义字体切换

<p align="center">
<a href="https://github.com/ayss2188/custom-font-switcher">
<img src="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/01-cover.png" alt="自定义字体切换模块" width="100%">
</a>
</p>

这个模块负责**保时捷三套配色，装完就用**。  
如果你想要的是**导入自己的字体、随时切换**，用主项目：

- 不内置字体，导入自己的 TTF / OTF / WOFF；
- 支持可变字体、多字重、字体库；
- 同样自带挂载、真实槽位、原子切换、开机保护；
- 同样有 Google 兼容、FontBridge Hook、应用字体适配；
- 字体工具箱支持本地选择、合成、拆字重、瘦身等。

<p align="center">

<a href="https://github.com/ayss2188/custom-font-switcher">
<img src="https://img.shields.io/badge/主项目-README-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="主项目 README">
</a>
<a href="https://github.com/ayss2188/custom-font-switcher/releases/latest">
<img src="https://img.shields.io/badge/主项目-下载-181717?style=for-the-badge&logo=github&logoColor=white" alt="主项目下载">
</a>

</p>

> 一句话：**要保时捷三套配色 → 子项目；要自己的字体 → 主项目。**  
> 两个不要同时安装，切换前先卸载另一个并重启。

<a id="compatibility"></a>

## 📱 兼容性

### 系统

| 系统 | 状态 |
|---|---|
| 澎湃 OS / HyperOS / MIUI | 主适配 |
| ColorOS（OPPO / 一加 / realme） | 主适配 |
| OriginOS（vivo / iQOO） | 主适配 |
| Flyme | 主适配 |
| One UI / MagicOS / EMUI / HarmonyOS AOSP | 通用适配 |
| Nothing OS / 原生 / Pixel / GSI | 兜底通用 |

其他厂商会自动发现未知字体分区，按真实槽位替换；未逐一实机验证。

### Root 管理器

| 管理器 | 支持 |
|---|---|
| Magisk v20.4+ | 支持；WebUI 需 KsuWebUI / WebUI X |
| KernelSU / SukiSU / APatch | 支持；不需要元模块 |
| 临时 root | 可用；重启后挂载消失属正常 |

Hook 需要 LSPosed，并勾选 Play 商店 + Google Play 服务。

<a id="faq"></a>

## ❓ 常见问题

<details>
<summary><b>刷完完全没变化？</b></summary>

<br>

1. 看 WebUI 的「实际挂载」「已替换槽位」是不是 0；
2. 小米 / 澎湃先去做一次「设置 → 字体 → 小米兰亭Pro」；
3. 检查是否还有别的字体模块或主题字体缓存；
4. 生成诊断报告看具体原因。

</details>

<details>
<summary><b>小米 / 澎湃只有部分界面变了</b></summary>

<br>

系统默认字体没有字重轴。  
到：

```text
设置 → 系统个性化 → 字体 → 小米兰亭Pro
```

切换一次即可。  
这一步和模块版本无关，每次刷完都要做一次。

</details>

<details>
<summary><b>Play 商店字体没变</b></summary>

<br>

1. 安装 FontBridge Hook；
2. LSPosed 启用 FontBridge；
3. 勾选 Play 商店 + Google Play 服务；
4. 模块内开启「谷歌字体兼容」；
5. 强制停止商店 / 重启。

旧版「Play 商店无法替换」在 4.7.0 已不成立。

</details>

<details>
<summary><b>Chrome / Gmail 又变回默认</b></summary>

<br>

打开「谷歌字体兼容」，并确认 Hook / LSPosed 状态正常。  
没有 Hook 时兼容不会假装生效。

</details>

<details>
<summary><b>能不能换成别的字体？</b></summary>

<br>

本模块只在三套内置配色之间切换。  
想用自己的字体，请用主项目：

[自定义字体切换模块](https://github.com/ayss2188/custom-font-switcher)

两个模块不能同时安装。

</details>

<details>
<summary><b>卡开机了怎么办？</b></summary>

<br>

再重启一次，模块会自动恢复「无字体」。  
仍不行：进安全模式或在管理器中禁用模块。

</details>

<details>
<summary><b>临时 root 重启后字体恢复？</b></summary>

<br>

临时 root 重启后 root 消失，bind mount 消失，字体恢复系统默认是正常现象。

</details>

<details>
<summary><b>卸载后字体还没恢复？</b></summary>

<br>

1. 正常重启一次；
2. 系统设置 → 字体 → 默认；
3. 主题商店 → 重置主题字体；
4. 仍异常再反馈机型、系统版本和诊断报告。

不要反复刷模块，先重启。

</details>

## 🛡️ 安全、隐私与卸载

```text
只读挂载，不写系统分区
不改 fonts.xml
除更新 / 下载 / 社区 / 报告外不联网
不收集、不上报
没有广告
```

卸载时：

- 停止全部字体替换；
- 恢复本模块停用过的 Google 组件；
- 删除字体库 `/data/adb/custom_font_lib`；
- 还装着主项目时保留共享字库，避免误删。

<a id="donate"></a>

## ❤️ 为爱发电

主项目和保时捷子项目共用同一套赞赏码和捐赠名单。  
服务器、OSS 存储、流量、Cloudflare Worker / D1 / R2、域名和测试设备都要成本；项目没有广告，不卖数据，基础功能不收费。

如果这个模块帮到了你，可以请我喝杯奶茶。赞赏完全自愿，不影响任何功能。

<p align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/support-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/support-light.png">
  <img src="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/support-light.png" alt="微信赞赏码" width="300">
</picture>

<br>
<sub>微信扫码赞赏 · 感谢每一位支持者</sub>

</p>

### 💝 捐赠名单

名单由主项目统一维护，管理端新增记录后同步：

<p align="center">

<a href="https://github.com/ayss2188/custom-font-switcher/blob/main/DONORS.md">
<img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Ffontadapt-prod.oss-cn-hangzhou.aliyuncs.com%2Ffontadapt%2Fdonors.json&query=%24.count&label=%E6%8D%90%E8%B5%A0%E4%BA%BA%E6%95%B0&color=ec4899&style=for-the-badge&logo=heart&logoColor=white&cacheSeconds=300" alt="捐赠人数">
</a>
<a href="https://github.com/ayss2188/custom-font-switcher/blob/main/DONORS.md">
<img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Ffontadapt-prod.oss-cn-hangzhou.aliyuncs.com%2Ffontadapt%2Fdonors.json&query=%24.total&label=%E7%B4%AF%E8%AE%A1&prefix=%C2%A5&color=f59e0b&style=for-the-badge&logo=buymeacoffee&logoColor=white&cacheSeconds=300" alt="累计赞赏">
</a>
<a href="https://github.com/ayss2188/custom-font-switcher/blob/main/DONORS.md">
<img src="https://img.shields.io/badge/%E6%9F%A5%E7%9C%8B%E5%AE%8C%E6%95%B4%E5%90%8D%E5%8D%95-DONORS.md-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="捐赠名单">
</a>

</p>

> 只显示公开记录；不想公开可以联系作者移除。

<a id="download"></a>

## ⬇️ 下载

<p align="center">

<a href="https://github.com/ayss2188/porsche-font/releases/latest">
<img src="https://img.shields.io/badge/GitHub-最新完整包-dc2626?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://github.com/ayss2188/porsche-font-lite/releases/latest">
<img src="https://img.shields.io/badge/GitHub-lite_更新包-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="Lite">
</a>
<a href="CHANGELOG.md">
<img src="https://img.shields.io/badge/更新日志-查看-0ea5e9?style=for-the-badge&logo=gitbook&logoColor=white" alt="Changelog">
</a>

</p>

### 当前版本

```text
完整包：v4.7.3
lite：v4.7.3
字体包：v1.2
```

| 包 | 下载 |
|---|---|
| 三合一完整包 | [porsche-font-multi-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-multi-v4.7.3.zip) |
| 718 完整包 | [porsche-font-718-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-718-v4.7.3.zip) |
| 911 完整包 | [porsche-font-911-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-911-v4.7.3.zip) |
| GT3 完整包 | [porsche-font-gt3-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-gt3-v4.7.3.zip) |

反馈请带：

```text
机型 / 系统版本 / 模块版本
完整包还是 lite
诊断报告
是否安装 Hook / LSPosed
能否复现
```

## 🙏 相关项目

- [自定义字体切换模块](https://github.com/ayss2188/custom-font-switcher)：导入自己的字体，随时切换
- [FontBridge](https://github.com/ayss2188/custom-font-switcher)：应用内字体 Hook
- [KsuWebUIStandalone](https://github.com/5ec1cff/KsuWebUIStandalone)：Magisk WebUI 入口

## ⚠️ 免责声明

本模块仅供机友交流学习与美化测试，请勿用于任何商业用途。  
内置字体随模块分发，仅供个人设备美化。  
使用 Root 模块存在风险，请确保自己能进安全模式或在管理器中禁用模块。

<div align="center">

**Made with ❤️ by 暗影双生**

<a href="#top">回到顶部</a>

</div>
