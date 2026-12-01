# surge-modules

自用 Surge 模块仓库。

## 模块列表

### Google One 30TB SKU 替换 (`GoogleOne30TB.sgmodule`)

- **安装链接（Raw）**：`https://raw.githubusercontent.com/or1g1nals/surge-modules/main/GoogleOne30TB.sgmodule`
- **作用**：在启用 `one.google.com` MITM 的前提下，将 `https://one.google.com/ai`（含 `/u/<n>/ai`）响应正文中的 30TB AI Pro 源 SKU 完整替换为 `com.google.one.30tb.m`：
  - `g1.ios.30tb.ai.pro.m` → `com.google.one.30tb.m`
  - `com.google.one.30tb.ai.pro.m` → `com.google.one.30tb.m`
  - `com.google.gemini.30tb.ai.pro.m` → `com.google.one.30tb.m`
- **前置要求**：Surge iOS 5.10.0+ / Surge Mac 5.6.0+（`CORE_VERSION>=20`），已开启 MITM 总开关并信任 Surge CA 证书。
- **注意**：
  - 使用负向环视避免前缀残留（不会生成 `g1.ios.com.google.one.30tb.m`）且不误伤带后缀的促销 SKU（如 `*.30tb.ai.pro.m.3month_ip_50p`）。
  - Surge iOS `[Body Rewrite]` 单次响应正文改写上限为 1 MB（macOS 为 10 MB）；若目标页面响应超过 1 MB，Surge 会跳过改写并在请求日志中记录提示。
  - 模块仅负责正文字符串改写，实际 App Store 报价与订阅可用性以设备收银台为准。
