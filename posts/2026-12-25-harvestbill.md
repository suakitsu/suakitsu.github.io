---
title: HarvestBill：纯本地、免 Root 的 Android 无感自动记账与 Android/iOS 端到端加密共享同步架构
date: 2026-12-25
slug: harvestbill
category: 项目记录
tags: [Kotlin, Android, SwiftUI, 端到端加密, 小工具]
repo: https://github.com/suakitsu/harvestbill
excerpt: 深度拆解 HarvestBill v2.4.0 的工程实现：无障碍 + 通知双引擎与外置 JSON 热更新、多层防重与 20 秒跨渠道尾号合并、基于坚果云 WebDAV + AES-256-GCM 的 Android/iOS 零服务器加密共享同步、严格全序 LWW 冲突合并，以及四周期防漂移定时记账引擎。
---

市面上的记账 App 普遍有两个让人很难坚持用下去的痛点：**手动记账太反人性，而云端自动记账又让人不放心隐私**。要么每喝一杯咖啡都要解锁手机点五六下，三天后就彻底放弃；要么需要把所有消费流水、银行短信和支付习惯明文上传到某个商业服务器，甚至在界面里塞满广告和理财推销。

为了做一个**真正 100% 本地优先、免 Root、无广告，但又足够顺手**的日常工具，我用 Kotlin + Jetpack Compose 写了 [HarvestBill](https://github.com/suakitsu/harvestbill)（目前已迭代至 **v2.4.0**，并且补齐了协议级互通的原生 **SwiftUI iOS 版**）。

这篇文章记录 HarvestBill 在**多源无感捕获与防重合并、零自建服务器的多人加密共享同步、跨端强最终一致性冲突解决、四周期防漂移定时引擎**以及**隐私安全红线**上的核心架构与代码实现。

## 一、整体架构：四路汇聚的纯本地数据流

HarvestBill 坚持单 Activity + 轻量手动依赖注入容器架构（`AutoLedgerApp`），底层采用 **Room（SQLite Schema v7，完整支持 v1 → v7 无损平滑迁移）** 与 Preferences DataStore。

所有账单数据通过四条入口统一汇聚到 `LedgerRepository`：

1. **多源无感捕获流水线**：无障碍服务（`AutoLedgerAccessibilityService`）+ 系统通知监听（`PaymentNotificationService`）+ 离线 ML Kit 中文 OCR（通知栏静音直达 / 系统快捷控制中心磁贴 `OcrQuickTileService` / 摇一摇识屏 / 相册选图）；
2. **四周期定时记账引擎**：`ScheduledBillPlanner` + 双层 `AlarmManager` 调度器；
3. **AI 语音对话账单管家**：支持自然语言多笔拆分记账、账单检索、批量修正与一键撤销；
4. **四合一统一快记面板**：手动 / 语音 AI / 识图 / 定时在同一浮层内无缝切换。

```text
┌──────────────┐  ┌──────────────┐  ┌─────────────────────────┐
│ 无障碍服务    │  │ 通知监听服务  │  │ 离线 ML Kit 中文 OCR     │
│ 微信/支付宝/  │  │ 银行 App 与   │  │ 通知栏直达 / 快捷磁贴 /  │
│ 14+ 电商页    │  │ 系统动账短信  │  │ 摇一摇 / 相册选图        │
└──────┬───────┘  └──────┬───────┘  └────────────┬────────────┘
       └─────────────────┼───────────────────────┘
                         ▼
             统一候选模型 (BillCandidate)
                         │
                         ▼
       ┌─────────────────────────────────────┐
       │ BillCaptureCoordinator + Deduplicator│
       │  ├─ DropDuplicate  ──▶ capture_logs │
       │  ├─ MergeIntoExisting ──▶ 合并补全   │
       │  └─ AcceptNew ──▶ 三层智能分类       │
       └─────────────────┬───────────────────┘
                         ▼
       120Hz 悬浮确认卡 (WindowManager) / 静默入账
                         │
                         ▼
      LedgerRepository ◀──▶ Room 本地数据库 (v7)
         │                         ▲
         ├─▶ 2.5D 丰收庄园引擎      └─▶ WebDAV AES-256-GCM 共享同步
         └─▶ StateFlow ──▶ Compose 3-Tab (账单 / 统计 / 设置)
```

## 二、无感捕获的真正难点：不是“抓不到”，而是“不乱抓、不重记”

做过 Android 无障碍与通知监听自动记账的开发者都知道，写出一个能匹配 `¥28.50` 的正则只要十分钟，但要让它在真实手机环境里**连续运行几个月既不漏记、也不误弹窗、更不把一笔银行卡快捷支付记成两笔**，才是真正耗费精力的地方。

### 1. 外置 JSON 动态规则引擎与页面防误触守卫

主流钱包和电商（微信、支付宝、QQ、京东、淘宝/天猫、美团、抖音、拼多多、小红书、盒马、山姆、滴滴、云闪付、数字人民币等）经常微调支付完成页的文案和布局。如果把所有规则写死在 Kotlin 代码里，每次上游改版都得发新 APK。

因此我们在内置专用解析器之外，设计了 `DynamicRuleEngine` + `assets/default_capture_rules.json` 外置动态规则引擎：用户可以直接在设置页检查热更新、导出/导入规则 JSON 或自定义小众银行短信规则，免发版适配新页面。同时，在界面解析层做了几道严格的防误触守卫：

- **微信聊天页隔离守卫**：精准区分聊天窗口里别人发的转账气泡/文字金额与真正的支付成功结果页；
- **下单确认页与推荐流截断**：支付完成页下方经常跟着“猜你喜欢”商品价格流，解析器在定位到支付成功锚点后立即截断下方推荐节点，防止把商品推荐价误抓为支付金额；
- **银行短信免 `READ_SMS` 权限**：通过系统通知监听捕获银行 App 动账与系统短信通知，全程不需要申请高危敏感的短信读取权限。

### 2. 多层防重与 20 秒跨渠道银行卡尾号合并（`BillDeduplicator`）

一笔真实消费在 Android 系统里往往会同时触发多次事件：
- 支付成功页刷新引发多次 `TYPE_WINDOW_CONTENT_CHANGED`；
- 微信/京东界面刚识别完，3 秒后银行短信通知又弹出来一条同金额扣款；
- 用户滑掉悬浮确认卡明确“忽略”了一笔账单，结果 10 秒后切回那个页面又触发一次。

但防重又**绝对不能“一刀切”**：如果用户在 20 秒内真的用微信连买了两笔 12 元的东西（比如先在青禾书店付 12 元，10 秒后在星河超市付 12 元），两笔都必须完整保留！

为此，`parser/BillDeduplicator.kt` 建立了 5 层精细化的状态判定机制，输出 `AcceptNew`、`MergeIntoExisting` 或 `DropDuplicate` 三种决策：

| 防护层级 | 触发窗口 | 核心行为 |
| --- | --- | --- |
| **手动忽略冷却** | `5 分钟` | 用户上滑忽略悬浮卡后写入 `ignoredKeys`，期间再次扫描到同订单/同指纹直接静默跳过 |
| **同页快照去重** | `30 分钟` | 基于 `fingerprint \| merchant \| orderToken \| rawSummaryHead` 构造页面签名，防止反复切回旧支付详情页重复弹窗 |
| **同渠道指纹冷却** | `20 秒 / 2 分钟` | 20 秒内严格比对商户名与显式订单号；不同商户或不同订单号放行，同一页面重复打开 2 分钟内拦截 |
| **跨渠道尾号合并** | `20 秒` | 例如电商/微信页已捕获但缺少银行卡尾号，随后银行通知到达时返回 `MergeIntoExisting`，自动补全更精确的商户名或支付方式而非新增重复账单 |
| **120Hz 悬浮窗防录屏** | 实时 | `ConfirmOverlayManager` 使用原生 `WindowManager` 硬件加速并默认开启 `FLAG_SECURE` 防隐私录屏；未授悬浮窗权限时安全拦截，绝不静默误入账 |

## 三、零自建服务器的多人共享账本：WebDAV + 端到端加密分片同步

情侣日常、家庭开支、室友合租或多人旅行 AA 是记账最高频的协作场景。但自建中心化同步服务器既要持续承担运维成本，又会打破“**数据 100% 归用户自己所有**”的隐私承诺。

HarvestBill 的解法是：**依托用户自己的免费坚果云或任意 HTTPS WebDAV 网盘作为“盲存储介质”，通过设备独立分片 + 端到端 AES-256-GCM 加密 + 严格全序 LWW 合并，实现零服务器的多人实时协作。**

### 1. 按设备分片存储，从物理层杜绝并发写覆盖

如果多台手机同时读写同一个 `ledger.json`，在没有中心锁服务的 WebDAV 上必然发生“后写覆盖先写”的数据丢失。

因此，每个共享账本在网盘中的目录结构严格按设备 ID 隔离分片：

```text
HarvestBill_Shared/
└── <bookId>/
    ├── device_<androidDeviceId>.hbenc   # 成员 A 的设备只写自己的加密分片
    └── device_<iosDeviceId>.hbenc       # 成员 B 的设备只写自己的加密分片
```

同步时，客户端会先拉取目录下**所有分片**（包含本机远端分片以防卸载重装后丢历史）在本地完成确定性合并，再把合并后的最新视图加密写回属于自己的 `device_<deviceId>.hbenc`。哪怕两个成员在同一秒钟分别记账并同步，也绝不会互相覆盖对方的文件。

### 2. GZIP + AES-256-GCM 密文封装与 Zip-Bomb 防护（`SharedSyncCrypto`）

网盘服务商看到的所有内容都是不可读的认证密文。在 `sync/SharedSyncCrypto.kt` 中，每份设备快照都先经 UTF-8 编码和 GZIP 压缩，再使用随机生成的 256-bit 房间密钥与 12 字节随机 IV 进行 `AES/GCM/NoPadding`（128-bit 认证标签）加密，封装为 `HBENC1:<iv>:<ciphertext>`，同时对解压明文和密文施加双向体积上限以防御异常或恶意 Zip-Bomb：

```kotlin
fun encryptCompressed(plaintextUtf8: String, roomKeyBase64: String): String {
    val keyBytes = Base64.getUrlDecoder().decode(roomKeyBase64.trim())
    require(keyBytes.size == KEY_BYTES) { "共享账本密钥无效" }

    val plainBytes = plaintextUtf8.toByteArray(Charsets.UTF_8)
    require(plainBytes.size <= MAX_DECOMPRESSED_BYTES) { "账本数据超出单次同步上限（16 MB）" }

    val compressed = ByteArrayOutputStream().use { bos ->
        GZIPOutputStream(bos).use { gz -> gz.write(plainBytes) }
        bos.toByteArray()
    }

    val iv = ByteArray(IV_BYTES).also { secureRandom.nextBytes(it) }
    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
    cipher.init(Cipher.ENCRYPT_MODE, SecretKeySpec(keyBytes, "AES"), GCMParameterSpec(GCM_TAG_BITS, iv))
    val ciphertext = cipher.doFinal(compressed)

    val ivB64 = Base64.getUrlEncoder().withoutPadding().encodeToString(iv)
    val ctB64 = Base64.getUrlEncoder().withoutPadding().encodeToString(ciphertext)
    val envelope = "$ENVELOPE_PREFIX$ivB64:$ctB64"
    require(envelope.length <= MAX_ENVELOPE_BYTES) { "加密后的同步包超出 8 MB 上限" }
    return envelope
}
```

创建人只需按 App 内置的 3 步向导在坚果云生成一次应用密码，随后复制一条 `harvestbill-share://v1/...` 邀请口令发到微信或 QQ——**其他成员不需要自己注册网盘**，打开 HarvestBill 自动识别剪贴板口令即可一键加入。口令解码器会强制校验证书协议必须为 `https://`，所有网盘密码与房间密钥落盘时均经 **Android Keystore / iOS Keychain** 硬件加密保护。

### 3. 严格全序（Strict Total-Order）LWW 冲突合并与最少转账 AA 结算

在无中心协调的多端离线编辑场景下，要保证**强最终一致性（Strong Eventual Consistency）**——即无论设备 A、B、C 的分片以什么顺序到达，最终合并出来的账本状态在所有设备上逐字节一致——比较函数必须构成**严格全序关系**，且绝不能依赖用户可手动修改的业务记账时间 `timestamp`。

`sync/SharedBookMergeEngine.kt` 设计了四级确定性裁决器 `compareSyncRecords`：

1. **修订版本优先**：比较 `max(updatedAt, deletedAt)`，较新者胜出；
2. **删除墓碑优先（Tombstone Wins）**：当修订时间戳恰好相等时，软删除墓碑（`deletedAt > 0`）优先，防止已删账单“幽灵复活”；
3. **来源设备 ID 字典序决胜**：比较 `originDeviceId`；
4. **规范化业务载荷 SHA-256 摘要兜底**：对金额、类型、分类、商户、渠道、备注、置顶与成员署名按固定分隔符拼接求 SHA-256，彻底消除任何平局可能。

```kotlin
fun compareSyncRecords(a: SyncTransactionRecord, b: SyncTransactionRecord): Int {
    val verA = maxOf(a.updatedAt, a.deletedAt)
    val verB = maxOf(b.updatedAt, b.deletedAt)
    if (verA != verB) return verA.compareTo(verB)

    val delA = a.deletedAt > 0L
    val delB = b.deletedAt > 0L
    if (delA != delB) return if (delA) 1 else -1

    val devCmp = a.originDeviceId.compareTo(b.originDeviceId)
    if (devCmp != 0) return devCmp

    return canonicalPayloadDigest(a).compareTo(canonicalPayloadDigest(b))
}
```

在此基础上，`computeAaSettlement` 还会实时汇总各成员的垫付总额、计算人均差额，并用贪心双指针算法匹配债权人与债务人，直接给出**转账次数最少的 AA 结算方案**。

### 4. Android 与原生 SwiftUI iOS 双端互通（及零成本云端打包）

现实里情侣或家人经常是一个用 Android、一个用 iPhone。为此我在仓库的 `ios/` 目录下独立构建了原生 **SwiftUI（iOS 17+，SwiftData 本地存储）** 客户端：

- **100% 协议对齐**：Swift 侧的 `SharedSyncCrypto.swift`、`SharedBookMergeEngine.swift` 与 `WebDavSyncTransport.swift` 完整复刻了 `HBENC1:` 密文格式、`harvestbill-share://v1/...` 邀请口令与 SHA-256 严格全序合并算法，安卓建账本、iPhone 贴口令立刻双向同步；
- **适配 iOS 系统边界的识图方案**：由于 iOS 不开放第三方无障碍读屏与通知监听，iOS 版提供了原生 `AppIntent`（`RecordBillFromScreenshotIntent`）+ **Apple Vision 离线中文 OCR**，可绑定快捷指令的「关闭微信/支付宝自动触发」「轻点背面两下」或「操作按钮」实现一步离线截屏入账；
- **零成本 GitHub Actions 打包**：通过 `.github/workflows/ios-ipa.yml` 在 `macos-15` 运行器上用 `xcodegen` 生成工程、跑完 `HarvestBillTests` 单元测试并产出无签 `HarvestBill-unsigned.ipa`，无需购买 Mac 或 $99 苹果开发者账号，配合 SideStore 即可免费自签安装。

## 四、四周期定时记账：固定基准日防漂移与事务级指纹防重

对于“每天定时转入支付宝小荷包、每隔 3 天攒钱、工作日通勤扣款、每月 31 号房租/发薪”这类周期账单，定时逻辑最容易在**日期漂移**、**大小月/平闰年**以及**国产 ROM 杀后台导致闹钟漏触发**这三个坑里翻车。

我将所有日期运算收敛进无 Android 依赖的纯 Kotlin 引擎 `service/ScheduledBillPlanner.kt`（方便纯 JVM 单测覆盖所有边界日期）：

- **每隔几天（`INTERVAL`，2–365 天）防漂移**：不采用“上次执行日 + N 天”这种一旦漏跑就会永久偏斜的算法，而是锚定固定基准日 `anchorDate`，通过 `ChronoUnit.DAYS.between(anchor, date) % rule.intervalDays == 0L` 锁定绝对节律；
- **每周多选（`WEEKLY`）**：用 7 位位掩码（`0b0011111` 工作日、`0b1100000` 周末）紧凑表达任意星期组合；
- **每月顺延（`MONTHLY`）**：通过 `date.dayOfMonth == minOf(rule.dayOfMonth, date.lengthOfMonth())` 自动将 29–31 号在 2 月（平闰年）或 30 天小月精准收敛到当月最后一天；
- **双层闹钟 + 确定性指纹绝对防重**：`ScheduledBillScheduler` 同时注册精确主闹钟与抗撤权非精确备份闹钟，叠加开机广播、时区/时间变更、覆盖升级与前台返回多重补录；执行层在 Room 事务内实时生成确定性指纹 `scheduled_<taskId>_<yyyy-MM-dd>`，保证哪怕多路补录同时撞车，同一任务同一天也**绝不重复入账**。

## 五、金额精度、2.5D 丰收庄园与隐私安全红线

在写下第一行代码时，我就给 HarvestBill 定了四条不可妥协的工程红线：

1. **全链路整数分与 `BigDecimal` 精度**：数据库和业务模型一律用 `Long`（单位：分）存储金额，输入解析统一走 `BigDecimal`（支持最高 12 位整数 + 2 位小数的千亿级金额），XLSX 报表汇总使用 `BigInteger` 防止累加溢出，彻底杜绝浮点精度误差；
2. **三层本地优先分类 + 可选脱敏 AI**：修改一次商户分类即永久记住（历史记忆优先）→ 160+ 中文高频商户词库与正则规则 → 可选 DeepSeek / OpenAI 兼容 HTTPS 接口脱敏兜底；
3. **硬件级凭据隔离与零明文 HTTP**：AI API Key、WebDAV 应用密码与共享房间密钥均由 Android Keystore AES-GCM 加密，全局开启 `usesCleartextTraffic="false"`，并通过 `backup_rules.xml` 与 `data_extraction_rules.xml` 明确把敏感凭据排除在系统云备份之外；
4. **解耦联动的 2.5D 丰收庄园**：为了给枯燥的记账加一点正向反馈，我利用 `LedgerChangeListener` 接口外挂了一个独立模块 `farm/` —— 全屏可拖拽缩放的 **2.5D 等距庄园大地图**。记账自动收获晨露与每日首记丰收币（支持删账防刷回滚）、零消费打卡与 5 阶段心愿果树，不喜欢游戏化的用户也可以在设置页一键隐藏入口，丝毫不侵入核心记账链路。

目前项目已包含 **76 项单元测试**（覆盖解析防重 47 项、定时周期 12 项、丰收庄园经济模型 9 项、多人加密同步与 AA 结算 8 项），并内置小米 HyperOS 专属解锁与防掉线 4 步向导。完整源码、APK 安装包与开发者文档已开源在：[suakitsu/harvestbill](https://github.com/suakitsu/harvestbill)。
