---
title: Use Neon with Cloudflare Workers
subtitle: Connect a Lakebase Postgres database to your Cloudflare Workers application
summary: >-
  Connecting Lakebase Postgres to Cloudflare Workers covers two approaches:
  Cloudflare Hyperdrive (recommended, included in all Workers plans), which
  pools connections across Cloudflare's network using native drivers like
  node-postgres, and the Neon serverless driver, which connects over HTTP or
  WebSockets without Hyperdrive. Use this guide when deploying a TypeScript
  Worker or full-stack app with the cf CLI and cloudflare.config.ts that queries
  Postgres and needs to choose between Hyperdrive's connection pooling and the
  serverless driver's lightweight setup.
enableTableOfContents: true
updatedOn: '2026-12-06T23:45:00.000Z'
---

[Cloudflare Workers](https://developers.cloudflare.com/workers/) is a serverless platform allowing you to deploy your applications globally across Cloudflare's network. It supports running JavaScript, TypeScript, WebAssembly, and [static assets](https://developers.cloudflare.com/workers/static-assets/) from a single project, making it a great choice for high-performance, low-latency web applications.

This guide demonstrates how to connect to a Lakebase Postgres database from your Cloudflare Workers application using two approaches:

- **[Hyperdrive](https://developers.cloudflare.com/hyperdrive/)** (recommended): Cloudflare's connection pooling service that reduces connection latency by handling database connection setup and connection pooling across Cloudflare's network. Hyperdrive is included in all Workers plans and supports native Postgres drivers like [node-postgres](https://node-postgres.com/).
- **[Neon serverless driver](/docs/serverless/serverless-driver)**: A low-latency Postgres driver designed for serverless environments that connects over HTTP or WebSockets.

<Admonition type="note">
Hyperdrive is the recommended approach as it provides optimized connection pooling and fast query routing by connecting directly to your database. When using Hyperdrive with Neon, use native Postgres drivers like node-postgres or Postgres.js instead of the Neon serverless driver.
</Admonition>

## Prerequisites

To follow along with this guide, you will need:

- A Neon account. If you do not have one, sign up at [Neon](https://neon.tech). Your Neon project comes with a ready-to-use Postgres database named `neondb`. We'll use this database in the following examples.
- A Cloudflare account. If you do not have one, sign up at [Cloudflare](https://dash.cloudflare.com/) to get started.
- [Node.js](https://nodejs.org/) (v22.18 or later) and [npm](https://www.npmjs.com/) installed on your local machine.
- The [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) installed globally:

  ```bash
  npm install --global cf
  ```

## Setting up your Neon database

### Initialize a new project

Log in to the Neon Console and navigate to the [Projects](https://console.neon.tech/app/projects) section.

1. Click the **New Project** button to create a new project.

2. In the Neon Console, navigate to **Postgres database** > **SQL Editor** from the sidebar, and run the following SQL command to create a new table in your database:

   ```sql
   CREATE TABLE books_to_read (
       id SERIAL PRIMARY KEY,
       title TEXT,
       author TEXT
   );
   ```

   Next, insert some sample data into the `books_to_read` table so that you can query it later:

   ```sql
   INSERT INTO books_to_read (title, author)
   VALUES
       ('The Way of Kings', 'Brandon Sanderson'),
       ('The Name of the Wind', 'Patrick Rothfuss'),
       ('Coders at Work', 'Peter Seibel'),
       ('1984', 'George Orwell');
   ```

## Setting up your Cloudflare Workers project

We'll scaffold a TypeScript Worker with `cf init`, which automatically sets up [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/), local development, and generated binding types.

<Tabs labels={["Hyperdrive (recommended)", "Neon serverless driver"]}>

<TabItem>

### Create a Hyperdrive user in Neon

To use Hyperdrive with Neon, you'll need to create a dedicated database role for Hyperdrive to use:

1. In the Neon Console, navigate to your project.
2. Select your branch from the project/branch menu at the top of the sidebar.
3. Under **Postgres database**, select **Roles**.
4. Click **Add role** and enter `hyperdrive-user` as the name (or your preferred name).
5. **Copy the password** that is generated. You'll use this password in the connection details in the next step.

### Get your Neon connection details for Hyperdrive

1. In the Neon Console, click **Connect** at the top of the sidebar.
2. Select the **branch**, **database**, and **role** (for example, `hyperdrive-user`) that Hyperdrive will connect through.
3. **Important**: Toggle **Connection pooling** off. Hyperdrive manages connection pooling, so you need the direct connection string.
4. Copy the connection string, which should look like this:

   ```bash
   postgresql://hyperdrive-user:PASSWORD@ep-cool-darkness-123456.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require
   ```

### Create a new Worker project (#create-a-new-worker-project-hyperdrive)

Run `cf init` to scaffold a new TypeScript Worker project:

```bash
cf init my-neon-worker
cd my-neon-worker
```

`cf init` installs dependencies, creates `cloudflare.config.ts` and `src/index.ts`, configures `dev`, `build`, `deploy`, and `typecheck` scripts in `package.json`, and generates initial types in `.cloudflare/types/index.d.ts`.

### Create a Hyperdrive configuration

If you are not already authenticated with your Cloudflare account, sign in with:

```bash
cf auth login
```

This opens a browser window to authorize the `cf` CLI with your Cloudflare account.

Now create a Hyperdrive configuration pointing to your Neon database:

```bash
cf hyperdrive create \
  --name my-neon-hyperdrive \
  --origin-scheme postgres \
  --origin-host ep-cool-darkness-123456.us-east-2.aws.neon.tech \
  --origin-port 5432 \
  --origin-database neondb \
  --origin-user hyperdrive-user \
  --origin-password "<PASSWORD>"
```

Replace the host, database, user, and password with the direct connection details from the Neon Console. The command outputs JSON containing the new configuration's `id` — copy that `id` for the next step.

### Install the node-postgres driver

For Hyperdrive, we'll use the native Postgres driver [node-postgres](https://node-postgres.com/):

```bash
npm install pg
npm install -D @types/pg
```

### Configure cloudflare.config.ts (#configure-cloudflare-config-hyperdrive)

Update `cloudflare.config.ts` to enable the `nodejs_compat` compatibility flag and bind your Hyperdrive configuration with `bindings.hyperdrive()`:

```ts filename="cloudflare.config.ts" shouldWrap
import { bindings, defineConfig } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-neon-worker',
    compatibilityDate: '2026-11-27',
    compatibilityFlags: ['nodejs_compat'],
    entrypoint,
    env: {
      HYPERDRIVE: bindings.hyperdrive({
        id: '<your-hyperdrive-id-here>',
        dev: {
          connectionString:
            'postgresql://hyperdrive-user:PASSWORD@ep-cool-darkness-123456.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require',
        },
      }),
    },
  },
});
```

Replace `<your-hyperdrive-id-here>` with the Hyperdrive `id` from the previous step, and set `dev.connectionString` to your direct Neon connection string.

<Admonition type="note">
Local development with `cf dev` requires `dev.connectionString` on `bindings.hyperdrive()` (or `dev: { remote: true }` to connect through your remote Hyperdrive configuration). Keep `sslmode=require` in the connection string — without it, local connections fail with `connection is insecure`. Avoid committing database credentials to version control.
</Admonition>

Regenerate TypeScript types so `env.HYPERDRIVE` is typed automatically:

```bash
cf workers types
```

### Implement the Worker script (#implement-the-worker-script-hyperdrive)

Update `src/index.ts` with the following code:

```ts filename="src/index.ts"
import { Client } from 'pg';

export default {
  async fetch(_request, env, ctx) {
    const client = new Client({
      connectionString: env.HYPERDRIVE.connectionString,
    });

    await client.connect();
    const result = await client.query('SELECT * FROM books_to_read;');

    // Clean up the client connection in the background
    ctx.waitUntil(client.end());

    return Response.json(result.rows);
  },
} satisfies ExportedHandler<Env>;
```

The `fetch` handler uses the typed `HYPERDRIVE` binding to connect to your Neon database through Cloudflare's connection pooling service.

<Admonition type="important">
When using Hyperdrive with Neon, always use native Postgres drivers like node-postgres (`pg`) or Postgres.js instead of the Neon serverless driver. Hyperdrive already provides optimized connection pooling and query routing for Workers.
</Admonition>

### Test the Worker locally (#test-the-worker-locally-hyperdrive)

Start the local development server:

```bash
cf dev
```

Open the local URL printed in the terminal (by default `http://localhost:5173`). It returns a JSON response with the list of books from the `books_to_read` table.

</TabItem>

<TabItem>

### Retrieve your Neon database connection string

In the Neon Console, click **Connect** in the nav to open the **Connect to your branch** modal to find your database connection string. Enable the **Connection pooling** toggle to add the `-pooler` option to your connection string. A pooled connection is recommended for serverless environments. For more information, see [Connection pooling](/docs/connect/connection-pooling).

Your pooled connection string should look similar to this:

```bash
postgresql://alex:AbC123dEf@ep-cool-darkness-123456-pooler.us-east-2.aws.neon.tech/neondb?sslmode=require&channel_binding=require
```

Keep your connection string handy for later use.

### Create a new Worker project (#create-a-new-worker-project-serverless)

Run `cf init` to scaffold a new TypeScript Worker project:

```bash
cf init my-neon-worker
cd my-neon-worker
```

### Install the Neon serverless driver

Install the [Neon serverless driver](/docs/serverless/serverless-driver):

```bash
npm install @neondatabase/serverless
```

### Configure cloudflare.config.ts (#configure-cloudflare-config-serverless)

Declare `DATABASE_URL` as a typed secret binding in `cloudflare.config.ts`:

```ts filename="cloudflare.config.ts"
import { bindings, defineConfig } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-neon-worker',
    compatibilityDate: '2026-11-27',
    entrypoint,
    env: {
      DATABASE_URL: bindings.secret(),
    },
  },
});
```

Regenerate TypeScript types so `env.DATABASE_URL` is typed as `string`:

```bash
cf workers types
```

### Implement the Worker script (#implement-the-worker-script-serverless)

Update `src/index.ts` with the following code:

```ts filename="src/index.ts"
import { Client } from '@neondatabase/serverless';

export default {
  async fetch(_request, env, ctx) {
    const client = new Client(env.DATABASE_URL);
    await client.connect();
    const { rows } = await client.query('SELECT * FROM books_to_read;');
    ctx.waitUntil(client.end());
    return Response.json(rows);
  },
} satisfies ExportedHandler<Env>;
```

The `fetch` handler queries the Neon database over WebSockets and closes the connection cleanly with `ctx.waitUntil(client.end())`.

### Test the Worker locally (#test-the-worker-locally-serverless)

Create a `.dev.vars` file at the root of the project directory with your pooled Neon connection string (`.dev.vars` is ignored by Git):

```text filename=".dev.vars"
DATABASE_URL=YOUR_NEON_CONNECTION_STRING
```

Start the local development server:

```bash
cf dev
```

Visit the local URL printed in the terminal (by default `http://localhost:5173`). It returns a JSON response with the list of books from the `books_to_read` table:

```json
[
  { "id": 1, "title": "The Way of Kings", "author": "Brandon Sanderson" },
  { "id": 2, "title": "The Name of the Wind", "author": "Patrick Rothfuss" },
  { "id": 3, "title": "Coders at Work", "author": "Peter Seibel" },
  { "id": 4, "title": "1984", "author": "George Orwell" }
]
```

</TabItem>

</Tabs>

## Deploying your application with Cloudflare Workers

### Authenticate with your Cloudflare account

If you haven't signed in yet, authenticate the `cf` CLI with your Cloudflare account:

```bash
cf auth login
```

### Deploy your Worker

- **If you used Hyperdrive**, your database connection is already configured on Cloudflare, so deploy directly:

  ```bash
  cf deploy
  ```

- **If you used the Neon serverless driver**, supply your `DATABASE_URL` secret on the initial deployment with `--secrets-file`:

  ```bash
  cf deploy --secrets-file .dev.vars
  ```

  Because `DATABASE_URL` is declared via `bindings.secret()`, `cf deploy` requires it to be provided when creating the Worker for the first time. You can pass `.dev.vars` or a dedicated production secrets file (such as `.env.production`). For subsequent deployments, run `cf deploy`.

  To update or rotate `DATABASE_URL` later on an existing Worker without redeploying, run:

  ```bash
  cf workers secrets update DATABASE_URL \
    --worker my-neon-worker \
    --type secret_text \
    --text "YOUR_NEON_CONNECTION_STRING"
  ```

`cf deploy` builds your project, uploads the Worker, and prints its `workers.dev` URL. Visit that URL in your browser or query it with `curl` to verify your deployment.

## Full-stack apps with Workers Static Assets

You can serve a frontend and Neon-backed API routes from the same Worker using [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) and the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/).

If you already have a Vite or full-stack web application (such as React, SvelteKit, or React Router), run `cf init .` in the project directory:

```bash
cf init .
```

`cf` detects your framework, installs `cf` and `@cloudflare/vite-plugin`, wires the plugin into `vite.config.ts`, and generates `cloudflare.config.ts`. From there, add your `HYPERDRIVE` or `DATABASE_URL` binding in `cloudflare.config.ts` and deploy with `cf deploy` — or connect your Git repository with [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) for automatic deployments on push.

## Removing the example application and Neon project

To delete your Worker, use the Cloudflare dashboard or run:

```bash
cf workers delete my-neon-worker
```

If you used Hyperdrive, delete the Hyperdrive configuration using its ID:

```bash
cf hyperdrive delete <HYPERDRIVE_ID>
```

To delete your Neon project, follow the steps outlined in the Neon documentation under [Delete a project](/docs/manage/projects#delete-a-project).

## Resources

- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/)
- [`cloudflare.config.ts` reference](https://developers.cloudflare.com/cf/projects/cloudflare-config/)
- [Cloudflare Hyperdrive](https://developers.cloudflare.com/hyperdrive/)
- [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/)
- [node-postgres](https://node-postgres.com/)
- [Neon serverless driver](/docs/serverless/serverless-driver)
- [Neon vs Cloudflare D1](/guides/neon-vs-cloudflare-d1)
- [Neon](https://neon.tech)

<NeedHelp/>
