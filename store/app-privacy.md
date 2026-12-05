# App Store 隐私问卷答案（App Privacy）

版本：1.0　对应构建：基于 `index.html` 的 Capacitor 包壳版
填在：App Store Connect → 你的 App → App Privacy

---

## 0. 前置字段

| 字段 | 填什么 |
|---|---|
| Privacy Policy URL | `https://github.com/acanxp-cyber/fieldreport/blob/main/docs/privacy.md`（建议换成正式域名页面） |
| User privacy choices URL | 留空（没有账号、没有服务端数据可删） |

---

## 1. 第一屏：Do you or your third-party partners collect data from this app?

**选 No.**

依据：Apple 对 "collect" 的定义是「把数据从设备传出去，并且访问时长超过实时处理所需」。本 App 的客户资料、照片、检查表、签字、评价全部写在设备本地的 `localStorage`，没有任何服务端接收，也没有 SDK 上报。

---

## 2. 逐项确认（全部落在「不收集」）

| 数据类型 | 是否收集 | 理由 |
|---|---|---|
| Contact Info（姓名、电话、地址） | 否 | 客户姓名/电话/地址只写本机 localStorage，不出设备 |
| Health & Fitness | 否 | 不涉及 |
| Financial Info | 否 | **不做收款、不接支付 SDK**，只有本地记账标记 |
| Location（精确/粗略） | 否 | 位置只用于给照片打地址戳，坐标不离开设备，也不上传 |
| Sensitive Info | 否 | 不涉及 |
| Contacts | 否 | 不读通讯录 |
| User Content（照片、其他文件） | 否 | 照片存在本机；只有用户自己点「发送」时才交给系统邮件/短信 App |
| Browsing History | 否 | 无浏览器 |
| Search History | 否 | 无搜索 |
| Identifiers（含 IDFA） | 否 | 不接广告 SDK，不取 IDFA |
| Purchases | 否 | 无内购，无订阅（Pro 若后续接入，需改为「是」） |
| Usage Data | 否 | 无埋点、无统计 SDK |
| Diagnostics（崩溃日志） | 否 | 未接崩溃收集 SDK；Apple 自己的 opt-in 诊断不算开发者收集 |

**Data used to track you：None**
**Data linked to you：None**
**Data not linked to you：None**

---

## 3. 会让答案变成「是」的改动（提前记下来，别踩）

| 一旦做了这件事 | 问卷要改 |
|---|---|
| 照片坐标调用在线反地理编码（Google/Mapbox） | Location → Coarse Location，用途 App Functionality，不关联身份，不用于追踪 |
| 把工单同步到云端 / 加登录 | Contact Info + User Content，用途 App Functionality，关联身份 |
| 接 Firebase / Sentry / 友盟等 | Usage Data + Diagnostics |
| 接 Stripe / 内购收款 | Purchases + Financial Info |
| 接广告 | Identifiers（IDFA）+ 追踪声明 + ATT 弹窗 |

---

## 4. 年龄分级问卷（App Age Rating）

全部选 **No / None**，结果 4+：

- 无卡通/幻想暴力、无写实暴力、无血腥
- 无性内容、无裸露
- 无脏话
- 无恐怖元素
- 无酒精/烟草/毒品
- 无赌博
- 无医疗/治疗建议（免责声明已写明不构成诊断）
- 无用户生成内容的公开传播（工单只在本机）
- Unrestricted Web Access：**No**（包壳后禁跳外链即可，`ios-shell` 里未开 WebView 自由跳转）

---

## 5. 出口合规（Export Compliance）

- `ITSAppUsesNonExemptEncryption = false`（已写进 CI 的 Info.plist 步骤）
- 理由：只用系统 HTTPS / Keychain 标准加密，属于豁免范围，不需要 CCATS 或年度自证报告

---

## 6. 内容版权（Content Rights）

选 **「Yes, it has the right to use all of the content」**：图标、截图、文案、照片模板均为自制。

---

## 7. 其它会被问到的

| 问题 | 答案 |
|---|---|
| Does your app use the Advertising Identifier (IDFA)? | No |
| Does your app contain ads? | No |
| Is your app designed for kids? | No |
| Does your app use in-app purchase? | No（当前） |
| Does your app require login? | No |
| Does your app need a demo account for review? | No |
| Sign in with Apple required? | 不适用 |

---

## 8. 审核可能追问 + 建议回复话术

**Q: 这看起来就是一个网页，为什么是 App？（Guideline 4.2）**
A: 说明离线能力与设备能力：包壳后 App 在无网络下完整可用，调用相机拍现场照片并把时间/GPS 写进图片，调用定位给照片打地址戳，调用本地存储保存工单，调用系统分享/邮件发送报告。请把它们说成"设备能力整合"，而不是"网页浏览"。

**Q: 数据存哪儿？**
A: 存设备本地，不上传。App 内「免责」区块已写明。

**Q: 为什么不给收款功能？**
A: 产品有意不做资金流转（避免成为支付中介），免责声明与 README 都有记录。

**Q: 隐私政策里 `[your email]` 是占位符？**
A: 提交前必须换成真实邮箱，否则会被打回。
