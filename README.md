# VanBot.Adapter

VanBot 的公开协议适配器。一个平台一个目录，源码在这里维护，装进 [VanBot.Core](https://github.com/Van-Zone/VanBot.Core) 的 `app/src/adapter/<名称>/` 就能用。

相关仓库：[VanBot](https://github.com/Van-Zone/VanBot) · [VanBot.Core](https://github.com/Van-Zone/VanBot.Core) · [VanBot.Plugin](https://github.com/Van-Zone/VanBot.Plugin)

## 一个适配器有什么

```
onebot11/
  client.ts            导出以 Adapter 结尾的类，继承 BaseAdapter，实现 connect / disconnect / callApi
  converter.ts         平台事件 ⇄ 框架统一事件、消息段
  types.ts             协议字段的类型
  config.schema.json   配置表单，网页控制台和桌面端共用
  package.json         自身依赖与文件清单
```

适配器是唯一允许出现平台细节的地方。插件只面对统一事件和能力判断，换平台不用改插件。

## 导入契约

适配器不能写 `../base.js` 这种相对路径——离开 Core 目录就断。统一按包名引：

```ts
import { BaseAdapter } from "vanbot-core/adapter"
import { registerBot } from "vanbot-core/core/botRegistry.js"
import { normalizeSegments } from "vanbot-core/core/messageUtils.js"
```

Core 侧有两处支撑，缺一不可：

- `app/package.json` 的 `exports`：`"./adapter"` 与 `"./core/*"`，供 node 自引用
- `app/tsconfig.json` 的 `paths`：把同样的名字映射到 `./src/...`，供 tsx 在运行 `.ts` 时解析

装进 `app/src/adapter/<名称>/` 之后位置没变，自引用照样成立，所以同一份源码在仓库里和装进框架后都能跑。

## 安装

1. 复制目录：把 `<名称>/` 整个放进 Core 的 `app/src/adapter/<名称>/`
2. 装依赖：`cd app && npm install`，适配器自己的依赖写在各自 `package.json` 里
3. 重启框架：适配器只在启动时扫一次

也可以走框架 CLI，读市场清单：

```
node bin/van.mjs adapter install <名称>
```

`sandbox`（网页模拟器）不在本仓库，它留在 Core，启动自检和调试插件要用。

## 适配器清单

| 适配器 | 接入方式 | 依赖 |
| --- | --- | --- |
| onebot11 | OneBot 11 协议，反向 WS / 正向 WS / HTTP 上报 | ws |
| milky | Milky 协议，WS 双向 | ws |
| satori | Satori 协议，WS / Webhook | ws |
| qq | QQ 官方机器人开放平台，AppID + Secret，WS / webhook | ws |
| telegram | Bot API 长轮询 | 无 |
| kook | KOOK 开放平台 | ws |
| discord | Discord Bot Gateway | ws |
| wechat | 微信公众号 / 服务号，回调收消息 + 客服消息接口发送 | 无 |
| minecraft | 服务器聊天，mineflayer 按需加载 | mineflayer（自装） |
| bilibili_live | 直播间弹幕 | ws |
| kuaishou_live | 直播间弹幕 | ws |

全部是平台公开接口，凭证由使用者在 `config.json` 里填自己的。读取本机聊天客户端数据库、抓 cookie 登录、逆向私有协议那一类适配器不会进这个仓库。

## 开发

类型检查和跑通 import 需要 Core 源码摆在同级目录：

```
git clone https://github.com/Van-Zone/VanBot.Core.git
git clone https://github.com/Van-Zone/VanBot.Adapter.git
cd VanBot.Adapter
npm install
npm run check
```

`tsconfig.json` 的 `paths` 指向 `../VanBot.Core/app/src`，克隆布局不一样就改那两行。没有 Core 时单个适配器跑不起来，这是刻意的：适配器依赖内核的 `BaseAdapter` 和事件模型，把内核复制一份进本仓库只会造出两套会走偏的实现。

## 提交前

- 不带任何账号凭证、cookie、token、AppSecret
- 不带本机绝对路径、私有域名
- `config.schema.json` 里敏感字段用 `"type": "secret"`，框架会读环境变量，日志里只报字段名
- 新增平台记得更新上面的清单表

## 许可

AGPL-3.0，见 [LICENSE](LICENSE)。
