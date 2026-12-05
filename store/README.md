# 上架物料清单（App Store）

| 物料 | 位置 | 状态 |
|---|---|---|
| App 图标 1024（无透明、无圆角） | `AppIcon-1024.png`（仓库根目录） | 已生成 |
| 图标全套尺寸 13 档 | 本地 `store/icons/` | 已生成 |
| 6.9" 截图 1320×2868 | 本地 `store/screenshots/6.9/` | 5 张 × 英/中 |
| 6.5" 截图 1242×2688 | 本地 `store/screenshots/6.5/` | 5 张 × 英/中 |
| 19 语区商店文案 | 本地 `store/metadata.json`（含 name/subtitle/keywords/promo/description） | 已写 |
| App 隐私问卷逐题答案 | `store/app-privacy.md` | 已写 |
| 隐私政策 | `docs/privacy.md` | 草案，提交前补真实邮箱 |
| iOS 包壳配置 | `ios-shell/` | 已写 |
| macOS 构建流水线 | `.github/workflows/ios.yml` | 已写 |

## 缺什么才能真的上传

1. Apple Developer Program 账号（个人 $99/年），拿到 **Team ID**
2. 发布证书 `.p12` + 密码
3. App Store 分发用 `.mobileprovision`
4. Apple ID 的 **App 专用密码**

把 1–4 填进仓库 Settings → Secrets and variables → Actions：

```
APPLE_CERT_P12_BASE64
APPLE_CERT_PASSWORD
APPLE_PROVISION_BASE64
APPLE_TEAM_ID
APPLE_ID
APPLE_APP_PASSWORD
```

填完之后，Actions 里点一次 `iOS build`，流水线会自动签名、导出 `.ipa` 并上传到 App Store Connect，
产物在 TestFlight 里就能看到；没填 Secrets 时，流水线只产出未签名的 `.xcarchive`（可用于验证能否编过）。

## 本地怎么跑

```bash
cd ios-shell
npm install
mkdir -p www && cp ../index.html www/index.html
npx cap add ios
npx cap sync ios
npx cap open ios     # 需要 macOS + Xcode
```
