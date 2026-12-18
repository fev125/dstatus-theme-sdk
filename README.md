# DStatus Theme SDK

DStatus 官方前台主题开发套件、官方起步模板（React 19 + Tailwind CSS v4 + TypeScript）、SDK v1.1（契约 `1.0`）文档与官方主题市场投稿规范。

> **最低面板版本**：**2.26.12.011 正式版及以上**完整支持 Theme SDK v1（测试通道 `2.26.12.009.dev-70` 起也已支持；`2.26.12.008` 仍使用旧版接口）。

## 3 分钟快速开始

```bash
# 生成 React 19 + Tailwind CSS v4 + TypeScript 起步模板
npx --yes dstatus@latest theme init my-theme
cd my-theme
npm install
npm run dev
```

内置全边界离线仿真沙箱（11 台涵盖全部边界态的节点、实时 WebSocket、2D/3D 世界地图、三网回程、双出口流媒体、网络质量与服务状态），`npm run dev` 启动时会自动探测本机 `127.0.0.1:5555` 主控并零配置联调，未检测到则自动回落全边界沙箱；显式连接远程站点只需加 `DSTATUS_TARGET=https://demo.vps.mom npm run dev`。

## 合规体检、打包与极简投稿

```bash
npm run build
npm run check:browser   # 静态检查与浏览器验收（加 -- --screenshots ./screenshots 可同步导出 3 张预览图）
npm run pack            # 跨平台纯 Node 打包出 out/<id>-<version>.zip
npx dstatus submit      # 推到公开 GitHub 仓库后免登录一键投稿到官方市场
```

也可以直接向 `https://market.dstatus.sh/api/submit` 发送 JSON `POST {"repo":"https://github.com/<owner>/<repo>"}`，或在 `https://market.dstatus.sh/submit` 粘贴仓库地址；官方审稿 Bot 会在零权限隔离沙箱中自动完成构建、体检、截 3 张图、安全审查并上架（原 GitHub PR 投稿流程保留为兼容备选）。

## 仓库目录

- `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`：给 AI Agent 的 10 条硬规则、一键投稿触发规范与标准工作流
- `templates/react/`：官方起步模板（React 19 + Tailwind CSS v4 + TypeScript）
- `docs/SDK.md`：Theme SDK v1（当前 1.1.0，契约 1.0）使用指南、首帧就绪表与长期兼容承诺
- `docs/配方.md`：高频开发配方（零抖动数字格、三网回程、主题自定义设置、前向能力探测）
- `docs/官方功能清单.md`：站长设置三档边界与全站能力映射
- `docs/审核标准.md` & `docs/投稿.md`：官方主题市场 T1–T5 审核标准与极简投稿 / PR 兼容流程
- `submissions/投稿单模板.md`：GitHub PR 兼容投稿单模板
