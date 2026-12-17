# Multi-database adapter design

Multiple named DB connections per generated/maintained project. Registry describes database capabilities, expected environment refs and native source operation patterns; no generic interpreter or attempt to force all DBs to identical ORM. The agent authors real server code using native library or appropriate ORM; blueprint manifests link operation node to source and policy. Studio's own optional SQLite index unrelated to app database.

```ts
// proposed manifest contract; not an implemented SDK
interface DatabaseAdapter {
  id: string;
  version: number;
  engine: 'postgresql'|'sqlite'|'mongodb'|'mysql'|'redis';
  runtime: 'server';
  capabilities: string[];
  dependencies: Record<string,string>;
  operationKinds: string[];
  configSchemaRef: string;
}
interface DatabaseConnection {
  id: string; adapterId: string; name: string;
  environmentRefs: Record<string,string>;
  policyId: string;
}
```

| Adapter | Initial operations | Driver candidate |
|---|---|---|
| PostgreSQL | select/insert/update/delete, joins, transaction | pg + optional Drizzle |
| SQLite | select/insert/update/delete, local transaction | supported SQLite driver + optional Drizzle |
| MongoDB | find/findOne/insertOne/updateOne/deleteOne/aggregate | official MongoDB driver |
| MySQL (later) | SQL CRUD, transaction | mysql2 + optional Drizzle |
| Redis (later) | get/set/expire/increment/delete | node-redis |

Verify runtime/platform compatibility and transaction capability against actual deployment. SQLite needs compatible runtime and persistent writable storage if local file DB; ephemeral serverless filesystem is not durable. Mongo transactions require suitable deployment; do not advertise universal support. Cross-DB workflow not an atomic distributed transaction; use explicit compensating business logic if appropriate. PostgreSQL first integration, SQLite and MongoDB next essential, MySQL/Redis defer until validated.

Data connection screen: ID/name/provider/env ref names, capabilities, schema introspection (read-only explicit consent), safe query/operation metadata, linked source node and test fixture; no raw credentials in manifest/agent context/log. Optional DB schema viewer relational vs collection vs key-value; do not require visual migration designer in MVP. For status no connection test simulated as real.

Safety: least-privilege DB user, server-only connection, separate local/disposable fixture DB, query timeouts/row limits, parameterized SQL, safe Mongo input selectors (do not accept unrestricted operators from untrusted client), no arbitrary MCP raw database execution. Propose migrations and inspect diff; execute only explicit authorized target, never production automatically. Each server action validates input, derives user identity from verified session, authorizes record access. Protect credentials and row content from context/logs. Native app source remains independently deployable.

Gate: at least one project declares two different database connections and valid separate native operation nodes; test PostgreSQL and SQLite and Mongo in disposable environments, including invalid query, missing env, authorization and secret absence. If a DB not available, label adapter untested; no marketing support claim. Document engine-specific capabilities and limits.
