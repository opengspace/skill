# Migration Checklist: 把现有 Fastify 项目改造为发布插件

老项目改造的核心难点不是「拆目录」,而是 **在拆的过程中不让 A 本地服务先崩**。这条路径上最常见的失败是同时改 A 和 B,然后两边的回归都没人能定位。

## 总原则:三步走,而不是一刀切

```
Step 1: 让 A 在新结构下还能跑起来,不动 B
Step 2: 让 A 发布成 npm 包,B 还在用旧实现
Step 3: 让 B 切到消费 npm 包,下掉旧的代码副本
```

每一步结束都要有一个**可运行的中间状态**。不要追求一次性大重构。

---

## Step 1: A 内部拆成三层 (无发布)

### 1.1 识别三层

打开 A 项目,把所有源文件按下面三类分桶:

| 层 | 判断标准 | 典型文件 |
|---|---|---|
| core | 不 import Fastify,不读 env,只接接口 | services/、repositories/、domain types |
| plugin | import Fastify,把 core 暴露成 routes | routes/、hooks/、decorators |
| local | 创建 Fastify 实例、读 env、装配具体 client | main.ts、env.ts、db/connection.ts |

**灰色文件怎么处理?** 三种典型灰色:
- "在 route handler 里直接写 SQL" → 把 SQL 抽到 repository,handler 只调用。这是 core 的边界。
- "在 service 里读 `process.env.JWT_SECRET`" → 把 secret 抽到构造参数。这是 local 的边界。
- "在 route 里用 fastify.decorate 给 service 注入依赖" → 保留 decorate,但接口定义移到 core。

### 1.2 物理移动文件

只移动,**不重写逻辑**。重写会引入 bug,让后面定位失败更难。

```bash
mkdir -p src/core src/plugin src/local
git mv src/routes src/plugin/routes
git mv src/services src/core/services
git mv src/repositories src/core/repositories
git mv src/main.ts src/local/main.ts
```

每移一批,跑一次本地启动,确认没炸。出现 import 失败 → 修 import path,不改逻辑。

### 1.3 抽 adapter 接口

把所有具体 db client 的依赖点收集起来。对每个依赖点:

1. 在 `src/core/types.ts` 写一个接口 (`ADatabase`、`AStorage`)。
2. 让 core 的 service 接受这个接口作为构造参数,而不是直接 import pg / mongodb。
3. 在 `src/local/main.ts` 里,把现在的 pg client 包一层实现 `ADatabase`。

这一步可能持续几天。**判定通过:** core/ 目录 `grep` 不出任何 fastify/pg/mongodb 的 import。

### 1.4 验收

- [ ] `grep -r "from 'fastify'" src/core/` 返回空
- [ ] `grep -r "process.env" src/core/` 返回空
- [ ] `grep -r "from 'pg'\|from 'mysql2'\|from 'mongodb'" src/core/` 返回空
- [ ] `grep -r "from 'pg'\|from 'mysql2'\|from 'mongodb'" src/plugin/` 返回空 (plugin 也不能直接 import,要走接口)
- [ ] A 的本地 dev server 跑得起来,接口都通

---

## Step 2: A 发布成 npm 包,B 还在用旧实现

### 2.1 加构建

参考 `templates/tsup.config.ts`。**关键点:`local/main.ts` 不在 entry 里**,因此不会被打进 dist。

### 2.2 配置 exports

参考 `templates/package.json.tmpl`。三个 entry:`.` / `./plugin` / `./core`。

不要导出 `./local`。这是给 A 自己用的,B 不应该 import 它。

### 2.3 先内部 dogfood

在 A 的 local/main.ts 里 `import { aPlugin } from "../plugin"`。

**判定通过:** A 用自己即将发布的 plugin 跑起来,功能没回归。这一步抓掉绝大部分发布前的问题。

### 2.4 发布

```bash
npm version 0.1.0
npm publish --access public  # scoped 包默认是 restricted
```

发到本地 verdaccio 或 GitHub Package Registry 也行,先把链路跑通。

---

## Step 3: B 切到消费 npm 包

### 3.1 B 装包

```bash
npm install @your-org/a-server
```

### 3.2 B 实现 adapter

按 `templates/plugin-types.ts.tmpl` 里的接口,在 B 里写 `postgres-db.ts`、`s3-storage.ts`,各自 `implements ADatabase` / `implements AStorage`。

**别试图复用 A 里的 adapter 实现。** B 的 db 是 postgres,A 的是 sqlite,根本不是同一种实现。

### 3.3 B 写新的 server entry

参考 `templates/local-main.ts.tmpl` 的结构,但 adapter 全部换成 cloud 实现:

```ts
import Fastify from "fastify";
import { aPlugin } from "@your-org/a-server";
import { postgresDb } from "./adapters/postgres-db";
import { s3Storage } from "./adapters/s3-storage";
import { getUserFromJwt } from "./auth";

const app = Fastify();

await app.register(aPlugin, {
  prefix: "/api/a",
  mode: "cloud",
  db: postgresDb,
  storage: s3Storage,
  auth: { enabled: true, getUser: getUserFromJwt },
});

await app.listen({ port: 8080 });
```

### 3.4 B 验收

- [ ] B 用新入口启动,跑全部 B 端集成测试
- [ ] B 端访问 plugin 暴露的所有 route,都返回正确数据
- [ ] 旧的「复制粘贴的业务逻辑」全部删掉
- [ ] CI 通过

---

## 决策规则:Mode 字段什么时候用

`APluginOptions.mode` 字段只在「基础设施适配器在两个上下文里行为不同」时使用。例如:

- 本地不打印结构化日志,云端要打印 → mode 分支合理
- 本地鉴权关闭,云端开启 → 由 `auth.enabled` 处理,**不要**走 mode
- 本地上传到文件系统,云端到 S3 → 由传入的 adapter 处理,**不要**走 mode

**红旗信号:** 当你写 `if (mode === "cloud") { ... 业务逻辑 ... }` 时,停下来。这通常意味着两个上下文其实在跑两个产品,plugin 抽象是错的。两个产品应该拆成两个 plugin,或干脆两个独立包。

---

## 风险点 / 常见坑

### 坑 1:在 plugin 里读 env

错误:

```ts
const dbUrl = process.env.DATABASE_URL;  // 不要在 plugin 里做
```

正确:plugin 接受 `db: ADatabase`,让 host 自己读 env 并构造 client。

### 坑 2:把 local entry 也导出了

错误:在 `package.json` 的 `exports` 里加 `./local`。

正确:local 只属于 A 自己。B 在自己的 repo 里写一个对应的 entry。

### 坑 3:options 里塞 connectionString

错误:

```ts
{
  mode: "cloud",
  db: { connectionString: process.env.DATABASE_URL },
}
```

这迫使 plugin 知道怎么构造 pg client。一旦换客户端 (postgres-js → pg),所有消费方都要改。

正确:在 host 里构造好 client,然后传入:

```ts
{
  mode: "cloud",
  db: postgresAdapter(myClient),
}
```

### 坑 4:把 plugin 用 peerDependencies 装错

`fastify` 必须是 `peerDependencies`,不是 `dependencies`。否则 plugin 里装一份,B 里又装一份,两个 Fastify 实例会冲突。

### 坑 5:core 引了 fastify 类型

错误:`import type { FastifyRequest } from "fastify"` 出现在 `core/`。

正确:把 `FastifyRequest` 这类依赖限制在 `plugin/` 里。core 用泛型 `Req = unknown` 或自定义接口。

### 坑 6:同时改 A 和 B

不要开两个 PR 同时改两边。先让 A 在新结构下稳定下来,再发包,再让 B 切。

---

## 「Open Library」考虑 (可选)

如果包要被**完全无关的团队 / 外部用户**消费 (像开源库那样),设计要更严格:

- options 字段必须可选,有合理默认值
- adapter 接口要文档化,提供 reference 实现
- 版本号严格遵守 semver,破坏性改动走 major
- 暴露的 type 表面要小 — 暴露得越多,后续破坏性改动越难

如果只是 A 团队自己两个 repo 共用,这些要求可以放宽。先想清楚消费场景是哪种。
