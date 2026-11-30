# firstpop-store（一爆 / First Pop）

一爆 First Pop（iOS）的**上架物料与合规仓**。App 本体由 Muse 用 Flutter 开发，不在本仓。
服务对象：个人开发者账号上架中国区 App Store，纯离线 App（蓝牙 BLE 连烘豆机，无服务器、无账号）。

## 已定事项（勿擅改）
- App 名称：`一爆 - 烘豆曲线记录`（App Store 名称，30 字符上限）
- 英文名：`First Pop`（`First Crack` 被美区两个 App 占用、`Crack Point` 工程味重，均已弃用；First Pop 中英区全干净）
- 副标题：`连接烘豆机，实时记录与回放烘焙曲线`
- Bundle ID：`com.firstpop.app`（**建 App 记录后永久不可改**；未建前可自由改）
- 联系/支持邮箱：`deities15@outlook.com`
- 账号类型：个人（Individual），商店页显示身份证真名
- 分发范围：中国区。纯离线 → 走 ICP 备案豁免，不走备案

## 命名决策记录
- 弃用 `浮烘`：App Store 零搜索语义（搜该词只出游戏、基金），且「浮烘」是茶叶工艺既有词，商标显著性弱。
- 未采用：`一炉 / One Roast`（手作量词，商标最好但搜索弱）、`风门`（器具黑话，太圈内）。
- 选定 `一爆`：烘焙圈公认的风味转折点，正是本 App 记录的核心对象（到一爆的时间、DTR），辨识度高于通用品类名。
- 三个候选均已用 iTunes Search API 查过中英双区，无同名 App。
- 英文名定 `First Pop`：与「一爆」是同一个声音意象（豆子第一次爆裂），不懂烘豆的人也能听懂；含 first 词根，出海时把 first crack 塞进关键词可接住搜索。

## 入口
- `index.html` — 隐私政策页（静态，无脚本无统计）。待推 GitHub Pages 作为 App Store Connect 的隐私政策 URL。

## 待办
- 等 Dee Tisi 确认 Muse 的 App 进度后：建公开仓 `firstpop-store` 推到 deities15-cloud、开 Pages、把最终 URL 回填。
- 拿 Team ID 与 App Store Connect API Key（`.p8` 放本仓 `.secrets/`，先建占位）后配 CI。
- 提交前必须先拿到 Apple 的 ICP 豁免（书面申请 + 手写签名 PDF）。
- 目录定名 `firstpop-store`（历史名 floatroast-store / yibao-store 作废，勿再用；拼音名被否）。

## 禁止
- 隐私政策不得加入任何与 App 实际行为不符的承诺：Muse 若接入 Sentry / Firebase / 任何分析 SDK，本页必须同步改写，否则豁免与审核都会失败。
- App 名称、图标、文案不得出现 myeroast / 米烘 等他人商标词。
- 不加任何联网功能（曲线社区、云同步、登录、排行），否则 ICP 豁免作废并触发 UGC 审核要求。

## 验证
- 用浏览器直接打开 `index.html`，确认无占位符残留、邮箱可点、标题为「一爆」。
- 推送 Pages 后访问根 URL，确认 HTTPS 正常且页面在手机上可读。
