# surge-modules

自用 Surge 模块仓库。

## Google One 30TB SKU 替换模块

Apple App Store（StoreKit）中内购商品 ID 与宿主 App 的 Bundle ID 强绑定，两个目标 SKU 分别属于不同 App，**使用时只开启与当前发起订阅的 App 对应的那一个模块**，不要同时开启：

| 目标 SKU | 所属 iOS App（Bundle ID） | 模块文件 | Surge 安装链接（Raw） |
|---|---|---|---|
| `com.google.one.30tb.m` | Google One（`com.google.one`） | `GoogleOne30TB.sgmodule` | `https://raw.githubusercontent.com/or1g1nals/surge-modules/main/GoogleOne30TB.sgmodule` |
| `com.google.GoogleMobile.30tb.m` | Google（`com.google.GoogleMobile`） | `GoogleMobile30TB.sgmodule` | `https://raw.githubusercontent.com/or1g1nals/surge-modules/main/GoogleMobile30TB.sgmodule` |

### 规则说明

- **拦截路径**：`https://one.google.com/ai`、`/plans`、`/subscribe`、`/upsell`、`/about/plans`（均兼容 `/u/<n>/` 多账号前缀）。
- **源 SKU 覆盖**：完整匹配并替换 `g1.ios.30tb.ai.pro.m`、`com.google.one.30tb.ai.pro.m`、`com.google.gemini.30tb.ai.pro.m`、`com.google.GoogleMobile.30tb.ai.pro.m`，避免残留旧前缀或误伤带后缀的促销 SKU（如 `*.30tb.ai.pro.m.3month_ip_50p`）。
- **前置要求**：Surge iOS 5.10.0+ / Surge Mac 5.6.0+（`CORE_VERSION>=20`），已开启 MITM 总开关并信任 Surge CA 证书。
- **已知边界**：
  - Surge iOS `[Body Rewrite]` 响应正文改写上限为 1 MB（macOS 为 10 MB），超限时 Surge 会跳过改写并在请求日志记录提示。
  - 若 App 内部订阅页走的是原生 Protobuf 接口（如 `subscriptionsmobile-pa.googleapis.com/.../GetDynamicStorefrontInfo`）而非 `one.google.com` 网页，纯 `[Body Rewrite]` 不会命中。
  - 模块仅完成正文 SKU 字符串改写，最终报价、地区资格与扣款结果以 App Store 收银台实测为准。
