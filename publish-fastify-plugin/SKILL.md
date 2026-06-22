---
name: publish-fastify-plugin
description: Use when a project needs to share business logic across two deployment environments (local app + cloud service) by publishing it as a reusable Fastify plugin / npm package, or when refactoring an existing monolithic Fastify service into a publishable "capability package" that another project can install and consume. Proactively invoke whenever the user mentions "把这块业务做成插件对外发布", "拆成 A/B 两个项目共用一份业务代码", "把 local 端和 cloud 端的 server 拆开但共用业务能力", "发布 fastify plugin 到 npm", "把 service 做成 SDK", "项目 A 发布插件、项目 B 消费", "refactor monolith into plugin + host", or shows signs of trying to share backend logic between a local-first app and a cloud deployment. Also use when reviewing a PR or plan that touches how business logic is split between local and cloud servers. Do NOT use for pure frontend component libraries, build tool plugins (Vite/webpack/eslint), or generic npm library scaffolding without the local/cloud dual-deploy shape.
---

# Publish Fastify Plugin

Turn a service into a reusable **capability package** so that the same business logic powers both a local-first app and a cloud service, without forcing a monorepo.

The core shape is always the same:

```
A 项目 (publisher / 能力源)
  ├── core        纯业务能力,无框架依赖
  ├── plugin      把业务能力注册成 Fastify routes
  └── local       A 自己本地运行的 server 入口(私有,不发布)

B 项目 (consumer / 云端)
  └── cloud       云端 server 入口,npm install @your/a-server 后 register
```

**一句话原则:** A 发布"能力包",B 引入"能力包";server 入口永远留在各自项目里。

---

## When to use this pattern

Use this when **all** of these are true:

1. The same business capability must run in two different deployment contexts (e.g., a local desktop app + a cloud SaaS).
2. The two contexts need different infrastructure adapters (local sqlite + filesystem vs. cloud postgres + S3), but the core logic is identical.
3. The team owns both ends, so a shared npm package is feasible (vs. an open-source library consumed by unknown callers).

If only one of {local, cloud} exists, just build the service directly — no need for the plugin split yet. If you need to share logic between unrelated teams, you're building a library, and the contract design is harder (read the "Open library" note in `references/migration-checklist.md`).

If the two contexts need materially different business behavior (not just different adapters), do NOT force them through one plugin — the abstraction will leak. Split into two packages or rethink the architecture first.

---

## The three-layer split

The publisher (A) project must keep three responsibilities cleanly separated. This is the load-bearing decision in the whole pattern — getting it wrong costs a lot of refactoring later.

### 1. `core/` — pure business capability

- Framework-agnostic. No Fastify imports here. No HTTP types.
- Houses services, repositories, domain types, and the option interfaces for adapters.
- Exports an entry function/class that takes injected dependencies (db, storage, logger).

**Why no framework in core:** every byte of Fastify coupling in `core/` becomes a tax when you want to reuse the logic from a CLI, a worker, or a test. Keep `core/` callable without spinning up a server.

### 2. `plugin/` — Fastify adapter

- Imports from `core/`, registers routes, hooks, decorators on the Fastify instance.
- Exposes a single Fastify plugin function and an options type.
- The options type is the **public contract** with the consumer. Design it to be stable (see "Designing plugin options" below).

### 3. `local/` — A's own server entry (private)

- Creates a Fastify instance, registers the plugin with **local** implementations of adapters (sqlite, filesystem, no auth).
- This directory is what A runs in development. **Do not export it from the package.** Consumers build their own entry.

If you ever feel tempted to share the local entry with B, that's a signal B's entry should be written fresh in B's repo. The local entry knows things B shouldn't (env vars, local paths, dev conveniences).

---

## Recommended A project structure

```
A/
├── src/
│   ├── core/
│   │   ├── services/
│   │   ├── repositories/
│   │   └── types.ts
│   │
│   ├── plugin/
│   │   ├── routes/
│   │   │   ├── task.route.ts
│   │   │   └── health.route.ts
│   │   ├── hooks/
│   │   │   └── auth.hook.ts
│   │   ├── types.ts
│   │   └── index.ts
│   │
│   ├── local/
│   │   └── main.ts
│   │
│   └── index.ts
│
├── package.json
└── tsup.config.ts
```

`src/index.ts` re-exports the three public surfaces:

```ts
// A 项目 src/index.ts
export { aPlugin } from "./plugin";
export { AService } from "./core";
export type { APluginOptions } from "./plugin/types";
```

Concrete file templates for `package.json`, `tsup.config.ts`, `plugin/types.ts`, and `local/main.ts` live in `templates/`. Read them when scaffolding.

---

## Designing the plugin options (the contract)

The `APluginOptions` type is what B (and any future consumer) sees. Bad options design is the #1 reason consumers end up forking the package. Take time here.

### Required fields

- `mode: "local" | "cloud"` — lets routes branch behavior legitimately (not just adapters). If you find yourself writing `if (mode === "cloud")` everywhere, that's a smell — see "Mode field" in `references/migration-checklist.md`.
- `db` — a database abstraction. Pass an interface, not a connection string. Define the interface in `core/types.ts`.
- `storage` — file storage abstraction (`upload`, `getUrl`).

### Optional fields

- `prefix?: string` — Fastify route prefix.
- `redis?` — only if used.
- `auth?: { enabled: boolean; getUser?: (req) => Promise<User> }` — `enabled: false` for local, `enabled: true` with a `getUser` callback for cloud.

### Anti-patterns to refuse

- **Don't pass raw infrastructure clients.** `db: PgClient` couples every consumer to pg. Use `db: ADatabase` where `ADatabase` is your interface.
- **Don't pass connection strings / URLs.** The plugin shouldn't know how to construct a client. The host constructs it.
- **Don't put secrets in options.** `apiKey`, `jwtSecret` belong in the host's env. The plugin receives a fully-configured adapter, not config values.
- **Don't pass request handlers as strings or paths.** Functions only.

Reference shape:

```ts
export type APluginOptions = {
  prefix?: string;
  mode: "local" | "cloud";
  db: ADatabase;
  redis?: ARedis;
  logger?: unknown;
  auth?: {
    enabled: boolean;
    getUser?: (req: FastifyRequest) => Promise<User>;
  };
  storage?: {
    upload: (file: Buffer) => Promise<string>;
    getUrl: (key: string) => Promise<string>;
  };
};
```

---

## Publisher side (A project) — how to work

### New project

1. Run `node` with the structure above (or copy `templates/`).
2. Define `core/types.ts` interfaces for all adapters first — `ADatabase`, `AStorage`, `AAuth`. **These interfaces are the actual product.**
3. Write `core/services/` against the interfaces.
4. Write `plugin/` to register routes from services.
5. Write `local/main.ts` with concrete local implementations of the adapters.
6. Configure `package.json` exports + `tsup.config.ts` (see templates).
7. `npm run build && npm publish` (or `npm publish --access public` for scoped).

### Existing project refactor

Follow the step-by-step process in `references/migration-checklist.md`. The short version:

1. Snapshot the existing code.
2. Identify what is core logic vs. Fastify glue vs. local entry.
3. Move files into the new structure — don't refactor logic during the move.
4. Extract adapter interfaces (`ADatabase`, etc.) so the moved code stops depending on concrete clients.
5. Get A's local server passing again before touching B.
6. B installs the package, writes its own entry with cloud adapters.

**Critical ordering:** always stabilize A's local server **before** wiring up B. If you try to fix both ends simultaneously you will lose track of which side introduced the regression.

---

## Consumer side (B project) — how to consume

1. `npm install @your/a-server`
2. In B's server entry:

```ts
import Fastify from "fastify";
import { aPlugin } from "@your/a-server";

const app = Fastify({ logger: true });

await app.register(aPlugin, {
  prefix: "/api/a",
  mode: "cloud",
  db: postgresDb,           // implements ADatabase
  storage: s3Storage,       // implements AStorage
  auth: {
    enabled: true,
    getUser: getUserFromJwt,
  },
});

await app.listen({ port: 8080 });
```

3. Implement the adapter interfaces (`ADatabase`, `AStorage`) once per consumer. They're defined in `@your/a-server`'s type exports — import them and `implements`.

**If B needs capabilities the plugin doesn't expose, the answer is always: go back and extend A's plugin, not fork the package.** Forking creates drift that bites later. The plugin boundary should be the only seam.

---

## Non-Fastify frameworks

The same three-layer shape works for Express, Koa, NestJS modules, Hapi plugins:

- `core/` stays the same (no framework).
- Replace `plugin/` with the framework's extension mechanism (Express router factory, Koa middleware factory, NestJS DynamicModule.forRoot, Hapi plugin object).
- Replace `local/main.ts` with that framework's bootstrap.

When the user is on a non-Fastify framework, walk through the same pattern and substitute the framework's plugin/registration mechanism. The adapter-injection principle (`APluginOptions` taking interfaces, not clients) is the load-bearing idea — framework is incidental.

---

## Common failure modes (watch for these)

- **`core/` importing Fastify types.** Refuse the import. Move the type to a route param or pass it through the plugin layer.
- **`local/` exported from package.** Remove from `exports` in `package.json`. Local stays local.
- **Options passing a `connectionString` instead of a constructed client.** Replace with an adapter interface.
- **`mode: "cloud"` branching on business logic, not just infrastructure.** That's two products hiding in one plugin. Split.
- **Plugin reading env vars directly.** Move to host — the plugin should be env-agnostic.
- **Tests in `plugin/` that need a real Fastify instance but also exercise core logic.** Move those to `core/` and test the service directly.

---

## Reference files

Read these when the corresponding question comes up:

- `references/migration-checklist.md` — step-by-step refactor for existing monolithic Fastify services. Includes decision rules for the `mode` field, "open library" considerations, and risk points.
- `templates/package.json.tmpl` — A project package.json with proper `exports` map.
- `templates/tsup.config.ts.tmpl` — A project build config with multi-entry exports.
- `templates/plugin-types.ts.tmpl` — `APluginOptions` and adapter interfaces (`ADatabase`, `AStorage`, `AAuth`).
- `templates/local-main.ts.tmpl` — A's local server bootstrap showing adapter injection.

When the user asks "how do I split my existing project", start with `references/migration-checklist.md`. When the user asks "what should package.json look like", point them at `templates/`.
