# VanBot.Adapter

VanBot 的公开协议适配器集合。一个平台一个目录，安装后落在 Core 的 `app/src/adapter/<名称>/`。

相关仓库：[VanBot](https://github.com/Van-Zone/VanBot) · [VanBot.Core](https://github.com/Van-Zone/VanBot.Core) · [VanBot.Plugin](https://github.com/Van-Zone/VanBot.Plugin)

## 现状

Core 仓库目前仍自带 `onebot11`、`qq`、`telegram`、`discord`、`kook`、`milky`、`satori`、`minecraft`、`bilibili_live`、`kuaishou_live`、`sandbox` 这些适配器，本仓库先占位，等导入契约定下来再迁。

## 为什么还不能直接搬

适配器里的导入是按「已经位于 Core 目录里」写的：

```ts
import { BaseAdapter } from "../base.js"
import { registerBot } from "../../core/botRegistry.js"
```

单独放到这个仓库，`../base.js` 不存在，类型检查、单测、CI 全部跑不起来。迁移前 Core 需要先提供稳定的导出面，例如：

```ts
import { BaseAdapter } from "vanbot-core/adapter"
```

适配器改成按包名导入，Core 通过 `package.json` 的 `exports` 暴露这些入口。改完之后，这个仓库加一个 `vanbot-core` 开发依赖就能独立开发和校验。

## 目标布局

```
onebot11/
  client.ts            导出以 Adapter 结尾的类
  converter.ts
  types.ts
  config.schema.json   配置表单，网页端和桌面端共用
  package.json         依赖、文件清单
```

`sandbox` 留在 Core，API 和桌面端的启动自检都要用它。

## 分发方式

- 市场清单指向本仓库发布出来的静态文件，安装时仍然写进 `app/src/adapter/<名称>/`
- 适配器自己的 npm 依赖写在各自 `package.json`，安装时一并安装
- 适配器只在框架启动时扫描，安装或更新后需要重启

## 提交前

等迁移完成会补上 `npm run check`，对每个目录做 `package.json` 与 `config.schema.json` 的解析校验，避免市场装到坏清单。

## 许可

AGPL-3.0，见 [LICENSE](LICENSE)。
