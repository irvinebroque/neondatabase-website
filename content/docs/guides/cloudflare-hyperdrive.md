---
title: Use Neon with Cloudflare Hyperdrive
subtitle: Connect Cloudflare Hyperdrive to your Lakebase Postgres database for faster
  queries
summary: >-
  Cloudflare Hyperdrive proxies and accelerates Lakebase Postgres queries from
  Cloudflare Workers by routing requests through a globally distributed
  connection pool, reducing per-request connection latency for serverless
  workloads. Use this guide when you need to connect a Workers application
  (node-postgres or postgres.js) to Neon via Hyperdrive using the cf CLI and
  cloudflare.config.ts, including typed Hyperdrive binding setup and Worker
  placement by region. Covers the sslmode=disable behavior in Hyperdrive local
  connection strings and local development with dev.connectionString or remote
  bindings.
enableTableOfContents: true
redirectFrom:
  - /docs/guides/hyperdrive
updatedOn: '2026-12-15T09:24:32.426Z'
---

[Cloudflare Hyperdrive](https://developers.cloudflare.com/hyperdrive/) is a serverless service that proxies queries to your database and accelerates them. It works by maintaining a globally distributed pool of database connections, and routing queries to the closest available connection.

This is specifically useful for serverless applications that cannot maintain a persistent database connection and need to establish a new connection for each request. Hyperdrive can significantly reduce the latency of these queries for your application users.

This guide demonstrates how to configure a Hyperdrive service to connect to your Lakebase Postgres database. It walks through creating a Workers application that connects to Neon directly and then switching that connection to Hyperdrive for improved performance.

## Prerequisites

To follow along with this guide, you need:

- A Neon account. If you do not have one, sign up at [Neon](https://neon.tech). Your Neon project comes with a ready-to-use Postgres database named `neondb`. We'll use this database in the following examples.

- A Cloudflare account. If you do not have one, sign up for [Cloudflare Workers](https://developers.cloudflare.com/workers/) to get started.

  **NOTE**: Hyperdrive is included in both the Workers Free and Paid plans. The Free plan has a daily limit on Hyperdrive database queries. The Paid plan has no query limit.

- The latest patch of a supported [Node.js LTS](https://nodejs.org/) release and [npm](https://www.npmjs.com/) installed on your local machine.

- The [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) installed globally:

  ```bash
  npm install --global cf@latest
  ```

## Setting up your Neon database

### Initialize a new project

1. Log in to the Neon Console and navigate to the [Projects](https://console.neon.tech/app/projects) section.

2. Click the **New Project** button to create a new project.

3. In the Neon Console, navigate to **Postgres database** > **SQL Editor** from the sidebar, and run the following SQL command to create a new table in your database:

   ```sql
   CREATE TABLE books_to_read (
       id SERIAL PRIMARY KEY,
       title TEXT,
       author TEXT
   );
   ```

   Next, we insert some sample data into the `books_to_read` table, so we can query it later:

   ```sql
   INSERT INTO books_to_read (title, author)
   VALUES
       ('The Way of Kings', 'Brandon Sanderson'),
       ('The Name of the Wind', 'Patrick Rothfuss'),
       ('Coders at Work', 'Peter Seibel'),
       ('1984', 'George Orwell');
   ```

### Retrieve your Neon database connection string

In the Neon Console, click **Connect** in the nav to open the **Connect to your branch** modal and find your database connection string.

Turn **Connection pooling** off. Hyperdrive manages connection pooling, so you need the direct connection string. Your connection string should look similar to this:

```bash
postgresql://neondb_owner:AbC123dEf@ep-cool-darkness-123456.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require
```

Keep your connection string handy for later use.

## Setting up your Cloudflare Workers application

### Create a new Worker project

Run `cf init` to scaffold a new TypeScript Worker project:

```bash
cf init neon-hyperdrive-guide
cd neon-hyperdrive-guide
```

`cf init` creates a [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) file, installs dependencies, and generates binding types in `.cloudflare/types/index.d.ts`.

To enable Node.js APIs needed by Postgres drivers and declare a `DATABASE_URL` secret for our initial direct-connection test, update `cloudflare.config.ts`:

```ts filename="cloudflare.config.ts"
import { bindings, defineConfig } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'neon-hyperdrive-guide',
    compatibilityDate: '2026-11-27',
    compatibilityFlags: ['nodejs_compat'],
    entrypoint,
    env: {
      DATABASE_URL: bindings.secret(),
    },
  },
});
```

### Implement the Worker script

Install your preferred Postgres driver:

<CodeTabs reverse={true} labels={["node-postgres", "postgres.js"]}>

```bash
npm install pg
npm install -D @types/pg
```

```bash
npm install postgres
```

</CodeTabs>

Now update `src/index.ts` in the project directory with the following code:

<CodeTabs reverse={true} labels={["node-postgres", "postgres.js"]}>

```ts filename="src/index.ts"
import { Client } from 'pg';

export default {
  async fetch(_request, env, ctx) {
    const client = new Client({ connectionString: env.DATABASE_URL });
    await client.connect();
    const { rows } = await client.query('SELECT * FROM books_to_read');
    ctx.waitUntil(client.end());
    return Response.json(rows);
  },
} satisfies ExportedHandler<Env>;
```

```ts filename="src/index.ts"
import postgres from 'postgres';

export default {
  async fetch(_request, env, ctx) {
    const sql = postgres(env.DATABASE_URL);
    const rows = await sql`SELECT * FROM books_to_read`;
    ctx.waitUntil(sql.end());
    return Response.json(rows);
  },
} satisfies ExportedHandler<Env>;
```

</CodeTabs>

The `fetch` handler gets called when the Worker receives an HTTP request and queries the Neon database for the list of books.

### Test the Worker locally

First, configure the `DATABASE_URL` secret for local development by creating a `.dev.vars` file at the root of the project directory:

```text filename=".dev.vars"
DATABASE_URL=YOUR_NEON_CONNECTION_STRING
```

<Admonition type="note">
If you use Postgres.js 4, remove `channel_binding=require` from `DATABASE_URL` in `.dev.vars`. Keep `sslmode=require`. With the parameter in place, local connections fail with `CONNECTION_CLOSED`. node-postgres works with the full string.
</Admonition>

Start the local development server:

```bash
cf dev
```

Visit the printed URL (by default `http://localhost:5173`) in your browser to test the Worker. It returns a JSON response with the list of books from the `books_to_read` table.

## Setting up Cloudflare Hyperdrive

With our Workers application able to query the database, we will now set up Cloudflare Hyperdrive to connect to Neon and accelerate the database queries.

### Create a new Hyperdrive service

Sign in to Cloudflare if you haven't already:

```bash
cf auth login
```

Create a new Hyperdrive configuration using your direct Neon database connection details:

```bash
cf hyperdrive create \
  --name neon-guide-drive \
  --origin-scheme postgres \
  --origin-host ep-cool-darkness-123456.us-east-2.aws.neon.tech \
  --origin-port 5432 \
  --origin-database neondb \
  --origin-user neondb_owner \
  --origin-password "<PASSWORD>"
```

This command creates a Hyperdrive configuration named `neon-guide-drive` and outputs JSON containing its `id`. Copy the `id` field for the next step.

### Bind the Worker project to Hyperdrive

Cloudflare Workers uses bindings to connect to Cloudflare resources. Update `cloudflare.config.ts` to replace `DATABASE_URL` with a typed `HYPERDRIVE` binding using `bindings.hyperdrive()`:

```ts filename="cloudflare.config.ts" shouldWrap
import { bindings, defineConfig } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'neon-hyperdrive-guide',
    compatibilityDate: '2026-11-27',
    compatibilityFlags: ['nodejs_compat'],
    entrypoint,
    env: {
      HYPERDRIVE: bindings.hyperdrive({
        id: '<your-hyperdrive-id>',
        dev: {
          connectionString:
            'postgresql://neondb_owner:AbC123dEf@ep-cool-darkness-123456.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require',
        },
      }),
    },
  },
});
```

<Admonition type="note">
Local development with `cf dev` requires `dev.connectionString` on `bindings.hyperdrive()` using your Neon connection string with `sslmode=require` (or `dev: { remote: true }` to connect through your remote Hyperdrive configuration). Without it, `cf dev` stops with an error indicating that `dev.connectionString` is required. Avoid committing database credentials to version control.
</Admonition>

Regenerate TypeScript types so `env.HYPERDRIVE` is available on `Env`:

```bash
cf workers types
```

### Update the Worker script to use Hyperdrive

Update `src/index.ts` to query the database through the `HYPERDRIVE` binding:

<CodeTabs reverse={true} labels={["node-postgres", "postgres.js"]}>

```ts filename="src/index.ts"
import { Client } from 'pg';

export default {
  async fetch(_request, env, ctx) {
    const client = new Client({ connectionString: env.HYPERDRIVE.connectionString });
    await client.connect();
    const { rows } = await client.query('SELECT * FROM books_to_read');
    ctx.waitUntil(client.end());
    return Response.json(rows);
  },
} satisfies ExportedHandler<Env>;
```

```ts filename="src/index.ts"
import postgres from 'postgres';

export default {
  async fetch(_request, env, ctx) {
    const sql = postgres(env.HYPERDRIVE.connectionString);
    const rows = await sql`SELECT * FROM books_to_read`;
    ctx.waitUntil(sql.end());
    return Response.json(rows);
  },
} satisfies ExportedHandler<Env>;
```

</CodeTabs>

### Optimize Worker placement

By default, Workers run in the data center closest to where the request was received. If your Worker makes multiple round trips to your database, you can reduce latency by placing the Worker closer to your database instead.

Specify the cloud region where your database is hosted by adding `placement` under `worker` in `cloudflare.config.ts`. For example, if your database is in AWS US East 1:

```ts filename="cloudflare.config.ts"
placement: {
  region: 'aws:us-east-1',
},
```

Or if your database is in Azure Germany West Central:

```ts filename="cloudflare.config.ts"
placement: {
  region: 'azure:germanywestcentral',
},
```

### Deploy the updated Worker

Deploy the updated Worker to Cloudflare Workers:

```bash
cf deploy
```

`cf deploy` builds and uploads the Worker and prints its public `workers.dev` URL. Visit that URL in your browser to test that the application works.

## Removing the example application and Neon project

To delete your Worker project, use the Cloudflare dashboard or run:

```bash
cf workers delete neon-hyperdrive-guide
```

Delete the Hyperdrive configuration using its ID:

```bash
cf hyperdrive delete <HYPERDRIVE_ID>
```

To delete your Neon project, follow the steps outlined in the Neon documentation under [Delete a project](/docs/manage/projects#delete-a-project).

## Example application

<DetailIconCards>

<a href="https://github.com/neondatabase/examples/tree/main/with-hyperdrive" description="Demonstrates using Cloudflare's Hyperdrive to access your Neon database from Cloudflare Workers" icon="github">Neon + Cloudflare Hyperdrive</a>

</DetailIconCards>

## Why sslmode=disable appears in Hyperdrive URLs

If you're using [Postgres.js](https://github.com/porsager/postgres) (or another library that requires SSL) with Neon and Hyperdrive, you might see an error like:

```text
PostgresError: connection is insecure (try using sslmode=require)
```

This happens because the local connection string generated by Hyperdrive includes `sslmode=disable`. While this may look insecure, it's by design and your database connection is still secure:

- Hyperdrive terminates SSL inside Cloudflare’s infrastructure.
- Your Worker connects to Hyperdrive over an internal `.hyperdrive.local` address; no SSL needed.
- Hyperdrive then connects to your database using the original connection string with `sslmode=require`, maintaining full SSL encryption upstream.

**Connection path:**

```text
Worker → Hyperdrive (.hyperdrive.local, no SSL)
Hyperdrive → Neon Database (SSL enabled)
```

This setup works in production. But for local development, libraries like Postgres.js may still reject the connection due to the local `sslmode=disable`.

For local development, keep `sslmode=require` in `dev.connectionString`, as shown in the setup steps above. You can also set `dev: { remote: true }` on `bindings.hyperdrive()` to test against your deployed Hyperdrive configuration in Cloudflare's network.

## Resources

- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/)
- [`cloudflare.config.ts` reference](https://developers.cloudflare.com/cf/projects/cloudflare-config/)
- [Cloudflare Hyperdrive](https://developers.cloudflare.com/hyperdrive/)
- [Neon vs Cloudflare D1](/guides/neon-vs-cloudflare-d1)
- [Neon](https://neon.tech)

<NeedHelp/>
