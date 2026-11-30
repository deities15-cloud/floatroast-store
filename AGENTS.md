# floatroast-store（一爆 / FloatRoast）

一爆 FloatRoast（iOS）的**上架物料与合规仓**。App 本体（Flutter）在 `F:\Workspace\2026projs\roaster-control`，不在本仓。
服务对象：个人开发者账号上架中国区 App Store，纯离线 App（蓝牙 BLE 连烘豆机，无服务器、无账号）。

## 已定事项（勿擅改）
- App Store 名称：`一爆 - 烘豆曲线记录`（30 字符上限内；ASC 记录当前名称仍为「一爆」，提审前改）
- 英文名：`FloatRoast`（2026-11-30 定案；`First Pop` 作废。iTunes 查重中英区均无同名 App，App 内分享卡本来就印 FloatRoast，与商店一致）
- 副标题：`连接烘豆机，实时记录与回放烘焙曲线`
- Bundle ID：`the1p0p.app`（**已建 App 记录，永久不可改**；ASC App id 6839455786，SKU `yibao-ios`，Team `J23R9B7XV5`）
- 联系/支持邮箱：`deities15@outlook.com`
- 账号类型：个人（Individual），商店页显示身份证真名
- 分发范围：中国区。纯离线 → 走 ICP 备案豁免，不走备案
- 价格：免费
- 隐私政策 URL：https://deities15-cloud.github.io/floatroast-store/

## 命名决策记录
- 弃用 `浮烘`：App Store 零搜索语义（搜该词只出游戏、基金），且「浮烘」是茶叶工艺既有词，商标显著性弱。
- 未采用：`一炉 / One Roast`（手作量词，商标最好但搜索弱）、`风门`（器具黑话，太圈内）。
- 选定 `一爆`：烘焙圈公认的风味转折点，正是本 App 记录的核心对象（到一爆的时间、DTR），辨识度高于通用品类名。
- 三个候选均已用 iTunes Search API 查过中英双区，无同名 App。
- 英文名定 `FloatRoast`：取「浮风烘焙」的意象（气流把豆子浮起来），直白、可讲给不懂行的人听；曾用 `First Pop`（豆子第一次爆裂的声音），2026-11-30 弃用，改回 FloatRoast。
- 仓与目录当前叫 `firstpop-store`（2026-11-30 建的公开仓）；英文名已改回 FloatRoast，是否一并改名为 `floatroast-store` 待定。`the1p0p` 只作 bundle ID 这类已锁定的技术标识。

## 入口
- `index.html` — 隐私政策页（静态，无脚本无统计），即 Pages 根地址。

## 待办
- ICP 豁免：`icp-exemption.pdf` 填中文姓名 → 打印 → 手写签名 → 扫描，提审时随「App 审核信息」附上（本文件与 `.secrets/` 不进公开仓）。
- 元数据全套（名称/副标题/描述/关键词/类别/分级/隐私标签）、截图、版本号切 1.0.0、提交 1.0 审核。

## 禁止
- 隐私政策不得加入任何与 App 实际行为不符的承诺：Muse 若接入 Sentry / Firebase / 任何分析 SDK，本页必须同步改写，否则豁免与审核都会失败。
- App 名称、图标、文案不得出现 myeroast / 米烘 等他人商标词。
- 不加任何联网功能（曲线社区、云同步、登录、排行），否则 ICP 豁免作废并触发 UGC 审核要求。

## 验证
- 用浏览器直接打开 `index.html`，确认无占位符残留、邮箱可点、标题为「一爆」。
- 推送 Pages 后访问根 URL，确认 HTTPS 正常且页面在手机上可读。
