# Apps

> 可运行的 AI Agent Web 应用 / 工具产品

本仓库专门放**可运行的 App**：每个 App 一个目录，自带 README 与运行说明，可单独打开或部署。

## 项目列表

| 目录 | 描述 | 在线 |
|------|------|------|
| [jieya-games](./jieya-games/) | 解压小站 —— 三个零广告的解压小游戏合集（粒子流沙盘 / 轮廓归位 / 连锁色块，单文件无依赖） | [试玩](https://x8c1d4nm8ddco.space.mcode.cn) |
| [nemesis-slicer](./nemesis-slicer/) | 仇人切切乐 —— 卡通角色切切乐小游戏（单文件 Canvas，零依赖） | [试玩](https://e8tt7si8gtcir.space.mcode.cn) |

## 约定

- 一个 App 一个顶层目录，目录名用英文 kebab-case。
- App 目录内自带 README：玩法/用途、运行方式、素材来源与已知问题。
- 能单文件跑的优先单文件；需要构建的放 `package.json` / `requirements.txt` 并在 README 里写明。
- 涉及密钥的配置只提交 `.example` 文件。

> 原先的 agent-daily 源码已移出本仓库；线上站点仍可访问：
> https://agent-daily.codebanana.app/
