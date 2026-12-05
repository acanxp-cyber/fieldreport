# FieldReport — Job Report for Solo Trades

现场作业日报工具：单人 / 2–3 人小技工干完活，5 分钟出一份能发给客户的完工报告。

> 当前仓库里是**高保真交互原型**（单文件 `index.html`），不是原生 App。用来验证信息架构、交互和文案，可直接在浏览器里跑。

**在线预览（GitHub Pages）**：<https://acanxp-cyber.github.io/fieldreport/> — 手机或桌面浏览器直接打开，数据只存本机 `localStorage`。

![新建工单](01-new-job.png)

## 现在能做什么

- **开工单**：客户姓名、电话、现场地址、工种（53 个，分 10 组）、现场备注
- **照片**：施工前 / 进行中 / 施工后分类，自动打日期时间 + GPS 地址戳，可在照片上圈画标注
- **工时与材料**：材料清单算钱、工时×时薪、附加费、税，自动汇总；系统另算一份真实耗时只在内部参考，**不印在客户报告上**
- **检查表**：按工种预置 8 条检查项，可逐条勾选、可一键套用模板
- **签字**：现场手写签字，或生成带 token 的远程签字链接（二维码 + 短信 / 邮件）
- **报告**：生成客户版报告页，可分享、可邮件 / 短信发送，底部含免责声明
- **客户评价**：五星 + 文字，本地留存
- **其它**：商户二维码（仅用于查看工单报告）、意见反馈、离线角标、浅色 / 深色双皮肤

## 语言

- 界面：**19 种** — en / es / zh / zh-Hant / ja / ko / vi / tl / ar / fr / de / it / nl / pl / tr / he / ru / pt / ht
- 检查表模板：**中文（简）、中文（繁）、西班牙语、英语** 四个完整版本，其余语言回落英文

阿拉伯语、希伯来语按 RTL 渲染，只作用于内容层，不会把外壳镜像。

## 本地运行

直接双击 `index.html`。要手机尺寸的独立窗口，Windows 上用 Edge：

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --app="file:///<路径>/index.html" --window-size=430,900
```

调试开关（拼在地址后面）：

```
#demo            打开示例工单详情
#demo&report     打开报告页
#demo&list       工单列表
#new             打开新建工单
#tab=profile     个人页
&lang=es         指定语言
&theme=dark      深色皮肤
```

## 目录

```
index.html            单文件应用（HTML + CSS + JS，无构建、无依赖）
01-new-job.png        界面截图：新建工单 / 53 工种分类
02-checklist-zh.png   界面截图：中文检查表
03-checklist-es.png   界面截图：西语检查表
04-report-zh.png      界面截图：客户报告页
docs/privacy.md       隐私政策草案（上架用）
```

## 设计边界（有意不做）

- 不做排班、派单、CRM、营销群发
- **不做收款**：零资金流转，只有报告和发票记账标记，不碰钱、不对账
- AI 只整理用户已说内容，不编造价格 / 工时 / 工序，不做故障诊断
- 真实耗时只做内部参考，不进客户报告

## 路线图

1. 原型定稿（当前阶段）
2. 包成 PWA：加 manifest + Service Worker，可装到桌面 / 手机主屏，先拿到真实用户
3. 原生外壳：Capacitor 包 WKWebView，补齐相机、文件、分享等系统能力
4. 上架 App Store / Google Play

## 免责

本仓库为原型，数据存 `localStorage`，不联网、不上传。请勿用于真实客户资料留存。

## License

未指定。商用前请先确定授权方式。# FieldReport — Job Report for Solo Trades

现场作业日报工具：单人 / 2–3 人小技工干完活，5 分钟出一份能发给客户的完工报告。

> 当前仓库里是**高保真交互原型**（单文件 `index.html`），不是原生 App。用来验证信息架构、交互和文案，可直接在浏览器里跑。

![新建工单](01-new-job.png)

## 现在能做什么

- **开工单**：客户姓名、电话、现场地址、工种（53 个，分 10 组）、现场备注
- **照片**：施工前 / 进行中 / 施工后分类，自动打日期时间 + GPS 地址戳，可在照片上圈画标注
- **工时与材料**：材料清单算钱、工时×时薪、附加费、税，自动汇总；系统另算一份真实耗时只在内部参考，**不印在客户报告上**
- **检查表**：按工种预置 8 条检查项，可逐条勾选、可一键套用模板
- **签字**：现场手写签字，或生成带 token 的远程签字链接（二维码 + 短信 / 邮件）
- **报告**：生成客户版报告页，可分享、可邮件 / 短信发送，底部含免责声明
- **客户评价**：五星 + 文字，本地留存
- **其它**：商户二维码（仅用于查看工单报告）、意见反馈、离线角标、浅色 / 深色双皮肤

## 语言

- 界面：**19 种** — en / es / zh / zh-Hant / ja / ko / vi / tl / ar / fr / de / it / nl / pl / tr / he / ru / pt / ht
- 检查表模板：**中文（简）、中文（繁）、西班牙语、英语** 四个完整版本，其余语言回落英文

阿拉伯语、希伯来语按 RTL 渲染，只作用于内容层，不会把外壳镜像。

## 本地运行

直接双击 `index.html`。要手机尺寸的独立窗口，Windows 上用 Edge：

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --app="file:///<路径>/index.html" --window-size=430,900
```

调试开关（拼在地址后面）：

```
#demo            打开示例工单详情
#demo&report     打开报告页
#demo&list       工单列表
#new             打开新建工单
#tab=profile     个人页
&lang=es         指定语言
&theme=dark      深色皮肤
```

## 目录

```
index.html            单文件应用（HTML + CSS + JS，无构建、无依赖）
01-new-job.png        界面截图：新建工单 / 53 工种分类
02-checklist-zh.png   界面截图：中文检查表
03-checklist-es.png   界面截图：西语检查表
04-report-zh.png      界面截图：客户报告页
docs/privacy.md       隐私政策草案（上架用）
```

## 设计边界（有意不做）

- 不做排班、派单、CRM、营销群发
- **不做收款**：零资金流转，只有报告和发票记账标记，不碰钱、不对账
- AI 只整理用户已说内容，不编造价格 / 工时 / 工序，不做故障诊断
- 真实耗时只做内部参考，不进客户报告

## 路线图

1. 原型定稿（当前阶段）
2. 包成 PWA：加 manifest + Service Worker，可装到桌面 / 手机主屏，先拿到真实用户
3. 原生外壳：Capacitor 包 WKWebView，补齐相机、文件、分享等系统能力
4. 上架 App Store / Google Play

## 免责

本仓库为原型，数据存 `localStorage`，不联网、不上传。请勿用于真实客户资料留存。

## License

未指定。商用前请先确定授权方式。
