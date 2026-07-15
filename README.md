# GameBuddy

GameBuddy 是一个中文游戏陪玩 / 陪练预约平台，按照你们 proposal 的核心设想实现了完整 MVP 闭环：

- 玩家端：注册登录、找陪玩、筛选、下单、模拟支付、聊天、确认完成、评价、投诉
- 陪玩端：资料管理、接单、服务状态流转、站内消息、收益记录、提现申请
- 管理端：用户认证、投诉处理、提现审核、订单总览、优质陪玩榜单
- 平台能力：订单状态自动流转、担保支付 / 自动退款、站内通知、订单私聊、评价沉淀、后台治理

## 技术栈

- Next.js 16 + React 19 + TypeScript
- Tailwind CSS v4
- Prisma Client + SQLite
- Vitest

## 主要页面

- `/` 首页与平台介绍
- `/login` / `/register` / `/forgot-password` 用户认证
- `/providers` 陪玩大厅
- `/providers/[id]` 陪玩详情与预约
- `/dashboard` 控制台
- `/orders` / `/orders/[id]` 订单中心与订单详情
- `/profile` 个人资料 / 陪玩资料
- `/wallet` 钱包与提现
- `/admin` 管理后台
- `/api/health` 健康检查

## 本地启动

在 `C:\Users\LI JIASEN\Desktop\gamebuddy\gamebuddy-web` 下运行：

```bash
npm install
npm run db:setup
npm run dev
```

生产模式：

```bash
npm run build
npm run start
```

## Railway 部署

这个项目当前使用 SQLite，因此更适合部署到 Railway 这类支持持久化磁盘的主机平台，不建议直接部署到 Vercel。

项目已经内置 Railway 所需文件：

- `railway.json`：构建、启动与健康检查配置
- `scripts/start-railway.mjs`：首次启动时自动把模板数据库复制到挂载卷
- `prisma/template.db`：带演示账号和演示数据的数据库模板

上线时需要在 Railway 为当前服务配置：

- 挂载一个 Volume 到 `/app/data`
- 环境变量 `DATABASE_URL=file:/app/data/dev.db`
- 环境变量 `SESSION_SECRET=你自己生成的长随机字符串`

推荐 CLI 流程：

```bash
npx @railway/cli login
npx @railway/cli init --name gamebuddy-web
npx @railway/cli up
npx @railway/cli volume add --mount-path /app/data
npx @railway/cli volume attach
npx @railway/cli variable set DATABASE_URL=file:/app/data/dev.db SESSION_SECRET=replace-with-a-long-random-string
npx @railway/cli redeploy
npx @railway/cli domain
```

说明：

- 首次部署成功后，应用会检查 `/app/data/dev.db` 是否存在
- 如果数据库不存在，会自动从 `prisma/template.db` 复制一份到挂载卷
- 后续重启或再次部署会继续使用同一个持久化数据库文件
- 如果以后你改了数据库结构，需要同步更新模板库或补迁移脚本

## 演示账号

- 管理员：`admin@gamebuddy.cn` / `GameBuddy123!`
- 玩家：`player1@gamebuddy.cn` / `GameBuddy123!`
- 陪玩：`provider1@gamebuddy.cn` / `GameBuddy123!`
- 演示第三方登录：
  - 微信演示账号：`wechat-demo@gamebuddy.cn`
  - QQ 演示账号：`qq-demo@gamebuddy.cn`

## 常用脚本

- `npm run dev`：开发模式
- `npm run build`：生产构建
- `npm run start`：生产启动
- `npm run lint`：ESLint 检查
- `npm run test`：Vitest 单元测试
- `npm run db:push`：初始化 SQLite 库表
- `npm run db:seed`：写入演示数据
- `npm run db:setup`：初始化数据库并写入种子数据

## 已实现的业务规则

- 订单创建后 15 分钟未支付自动超时
- 订单支付后 5 分钟未接单自动退款
- 陪玩提交完成后，玩家 24 小时未确认则自动完成
- 订单支付采用平台担保，确认完成后再结算给陪玩
- 订单完成后可评价
- 订单进行中 / 完成后可投诉，管理员可裁决并退款
- 陪玩可发起提现，管理员可审核通过或驳回

## 当前说明

- 支付、提现、第三方登录均为课程项目演示沙箱流程，不接真实网关
- 聊天与通知采用站内消息 + 页面自动刷新机制，适合课程演示与部署
- 数据库初始化使用项目内 SQLite 初始化脚本，避免不同机器上 Prisma schema engine 的兼容问题

## 验证结果

已通过：

- `npm run db:setup`
- `npm run lint`
- `npm run build`
- `npm run test`
- 本地 `npm run start` 后访问 `/api/health`
