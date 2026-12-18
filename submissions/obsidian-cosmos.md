# Obsidian Cosmos · 深空星海

## 基本信息

- **主题 ID**　`obsidian-cosmos`
- **主题名称**　Obsidian Cosmos · 深空星海
- **版本号**　`1.0.0`
- **一句话简介**　黑金配色的服务器监控主题。在星图上查看节点分布，跟踪资源占用、三网延迟与服务状态。
- **作者 / 维护者**　Colex（[CarterLeo652](https://github.com/CarterLeo652)）
- **开源协议**　[MIT](https://github.com/CarterLeo652/dstatus-theme-obsidian-cosmos/blob/v1.0.0/LICENSE)
- **源码仓库地址（HTTPS）**　https://github.com/CarterLeo652/dstatus-theme-obsidian-cosmos
- **对应 Commit / Tag**　[724f4eb](https://github.com/CarterLeo652/dstatus-theme-obsidian-cosmos/commit/724f4eb604b618bdbe5a6886d0ab6066472ffca9) · [v1.0.0](https://github.com/CarterLeo652/dstatus-theme-obsidian-cosmos/releases/tag/v1.0.0)
- **发行包 ZIP 下载地址（HTTPS）**　https://github.com/CarterLeo652/dstatus-theme-obsidian-cosmos/releases/download/v1.0.0/obsidian-cosmos-1.0.0.zip
- **ZIP SHA-256**　`112740419234323f08162a081f8cee79b75e5ae89851b1fed3b523b039779fe8`

## 兼容范围与功能覆盖

- **SDK 主版本**　`theme.sdk: 1`
- **最低主控版本**　`>=2.26.12.011`
- **接管页面**
  - [x] `home` 首页
  - [x] `node` 节点详情
  - [x] `network-quality` 网络质量
  - [x] `service-status` 服务状态，含 `standalone` 独立页面
- **自定义设置**　支持强调色、星空亮度与密度、地球自转与定位、动效强度、低功耗模式和紧凑节点卡片等选项。

## 预览截图

主题采用固定深色设计，保留访客的跨主题明暗偏好。以下截图来自 v1.0.0 实际渲染的离线沙箱，分别展示系统浅色、深色偏好与手机布局。

### 桌面端 · 系统浅色偏好（1440 × 900）

![系统偏好浅色时，主题保持深色](https://raw.githubusercontent.com/CarterLeo652/dstatus-theme-obsidian-cosmos/v1.0.0/docs/market/desktop-light.png)

### 桌面端 · 系统深色偏好（1440 × 900）

![首页节点地球和三网卡片](https://raw.githubusercontent.com/CarterLeo652/dstatus-theme-obsidian-cosmos/v1.0.0/docs/market/desktop-dark.png)

### 移动端（390 × 844）

![移动端节点总览](https://raw.githubusercontent.com/CarterLeo652/dstatus-theme-obsidian-cosmos/v1.0.0/docs/market/mobile.png)

## 自检确认

- [x] `npm run check:browser` 18 个场景通过，0 错误、0 自检警告。
- [x] 已验证全边界沙箱及 `empty`、`disconnect`、`error`、`denied` 四类整页异常态。
- [x] 数据通过主题 SDK 获取，无绕过 SDK 的请求、动态代码执行或第三方统计追踪。
- [x] `settings.schema.json` 只包含公开展示配置，无密钥或凭据。
- [x] 使用系统字体与 Lucide 等图标，发行包随附第三方许可，无外部明文 HTTP 资源。
- [x] 当 `config.branding.showDStatusLink` 为真时，页脚显示 DStatus 链接。

在 Node.js 24 与 Chromium 下运行 `npm ci`、`npm run pack` 和 `npm run check:browser`。另将发行包解压后运行 `dstatus theme check --browser --json --dir <解压目录>`，18 个场景全部通过，0 错误、0 警告，无横向溢出。

## 首次投稿

首页将地区筛选与三维地球联动，可切换综合和三网读数。网络质量页支持晚高峰回看和多节点对比。节点详情可查看带宽、资源、流量和 IP 信息，独立服务状态页可回看可用性与故障历史。
