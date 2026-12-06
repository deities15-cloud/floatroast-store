# floatroast-store（一爆 / FloatRoast）

一爆 FloatRoast（iOS）的**上架物料与合规仓**。App 本体（Flutter）在 `F:\Workspace\2026projs\roaster-control`，不在本仓。
服务对象：个人开发者账号上架中国区 App Store，纯离线 App（蓝牙 BLE 连烘豆机，无服务器、无账号）。

## 已定事项（勿擅改）
- App Store 名称：`一爆 - 烘豆曲线记录`（2026-11-30 已通过 ASC API 写入并读回确认，现为线上生效值；曾误记为「仍是「一爆」、提审前改」，已作废）
- 英文名：`FloatRoast`（2026-11-30 定案；`First Pop` 作废。iTunes 查重中英区均无同名 App，App 内分享卡本来就印 FloatRoast，与商店一致）
- 副标题：`连接烘豆机，实时记录与回放烘焙曲线`
- Bundle ID：`the1p0p.app`（**已建 App 记录，永久不可改**；ASC App id 6839455786，SKU `yibao-ios`，Team `J23R9B7XV5`）
- 联系/支持邮箱：`floatroast@proton.me`（用户可见的唯一入口：隐私政策页与支持页）。`deities15@outlook.com` 仅用于备案/商店账号类事务，已提交的豁免与备案材料里保持该地址不变。
- 账号类型：个人（Individual），商店页显示身份证真名
- 分发范围：中国区。纯离线 → 首版走 ICP 备案豁免；工信部 App 备案并行推进（域名 firstpop.cn），作为上架后被复议下架的兜底
- 价格：免费
- 隐私政策 URL：https://deities15-cloud.github.io/floatroast-store/

## 命名决策记录
- 弃用 `浮烘`：App Store 零搜索语义（搜该词只出游戏、基金），且「浮烘」是茶叶工艺既有词，商标显著性弱。
- 未采用：`一炉 / One Roast`（手作量词，商标最好但搜索弱）、`风门`（器具黑话，太圈内）。
- 选定 `一爆`：烘焙圈公认的风味转折点，正是本 App 记录的核心对象（到一爆的时间、DTR），辨识度高于通用品类名。
- 三个候选均已用 iTunes Search API 查过中英双区，无同名 App。
- 英文名定 `FloatRoast`：取「浮风烘焙」的意象（气流把豆子浮起来），直白、可讲给不懂行的人听；曾用 `First Pop`（豆子第一次爆裂的声音），2026-11-30 弃用，改回 FloatRoast。
- 仓与目录 = `floatroast-store`（2026-11-30 由 `firstpop-store` 改名，GitHub 自动重定向旧地址）；`the1p0p` 只作 bundle ID 这类已锁定的技术标识，不当对外名字。

## 入口
- `index.html` — 隐私政策页（静态，无脚本无统计），即 Pages 根地址。

## 待办
- ICP 豁免：`icp-exemption.pdf` 已填姓名并嵌入手写签名图（`.secrets/signature.png`，2026-11-30，无需打印扫描），提审时随「App 审核信息」附上（PDF 与 `.secrets/` 不进公开仓）。改 HTML 后需重导出：浏览器 Print to PDF（A4、preferCSSPageSize）。
- 工信部 App 备案（腾讯云）：域名 firstpop.cn 已注册并实名通过，云资源用 150.158.179.40（包年包月，到期 2027-10-26）；备料清单见 `beian-checklist.md`。提交时机＝本轮审核结束、商店名改成 `一爆 - 烘豆曲线记录` 之后（2026-12-01 决定，不抢「域名实名满 3 天」那个点）。
- 元数据全套（名称/副标题/描述/关键词/类别/分级/隐私标签）、截图、版本号切 1.0.0、提交 1.0 审核。

## 禁止
- 隐私政策不得加入任何与 App 实际行为不符的承诺：Muse 若接入 Sentry / Firebase / 任何分析 SDK，本页必须同步改写，否则豁免与审核都会失败。
- App 名称、图标、文案不得出现 myeroast / 米烘 等他人商标词。
- 不加任何联网功能（曲线社区、云同步、登录、排行），否则 ICP 豁免作废并触发 UGC 审核要求。

## 验证
- 用浏览器直接打开 `index.html`，确认无占位符残留、邮箱可点、标题为「一爆」。
- 推送 Pages 后访问根 URL，确认 HTTPS 正常且页面在手机上可读。
