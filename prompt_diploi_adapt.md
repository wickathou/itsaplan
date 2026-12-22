You are working in a Diploi development environment. Start from a fresh checkout of:

`git@github.com:wickathou/itsaplan.git` (branch `main`; use HTTPS `https://github.com/wickathou/itsaplan.git` only if SSH access is unavailable).

Goal: make all components of this Bun monorepo run successfully on Diploi in development, with the web app usable in a browser, and leave the repository with a sanitized `diploi.yaml`. Do not change application source code unless a real incompatibility requires it. Follow `/app/AGENTS.md`; use Bun only.

## 1. Inspect before changing anything

- Work in the shared `/app` folder. If it is not already a checkout of the repository, clone it there or restore the missing files from git.
- Use `deployment_status`, `diploi status`, `diploi describe`, and component logs to see what is currently configured.
- Do not overwrite unrelated existing config or user changes.
- The repository must not contain secrets in any committed file.

The known working deployment uses `component-bun#v1.3.8` for all four components. Do not use `component-nextjs` for `web`; it does not run this monorepo's Bun/Next development command correctly.

## 2. Add `/app/diploi.yaml`

Use this configuration:

```yaml
diploiVersion: v1.0
development:
  env:
    include:
      - postgres.*
      - minio.*
components:
  - name: api
    identifier: api
    folder: /apps/api
    package: https://github.com/diploi/component-bun#v1.3.8
    hosts:
      - identifier: app
        name: app
        port: 3000
    containerCommands:
      developmentStart: bun run --watch src/index.ts
    env:
      include:
        - postgres.DATABASE_URL
        - minio.MINIO_ROOT_PASSWORD:S3_SECRET_ACCESS_KEY
        - minio.MINIO_ROOT_USER:S3_ACCESS_KEY_ID
        - minio.MINIO_ENDPOINT:S3_ENDPOINT
        - name: S3_BUCKET
          value: planner-attachments
        - name: S3_REGION
          value: us-east-1
        - name: API_PORT
          value: '3000'
        - web.APP_ENDPOINT:APP_URL
        - name: API_URL
          value: '${APP_ENDPOINT}'
  - name: worker
    identifier: worker
    folder: /apps/worker
    package: https://github.com/diploi/component-bun#v1.3.8
    containerCommands:
      developmentStart: bun run --watch src/index.ts
    env:
      include:
        - postgres.DATABASE_URL
        - minio.MINIO_ROOT_PASSWORD:S3_SECRET_ACCESS_KEY
        - minio.MINIO_ROOT_USER:S3_ACCESS_KEY_ID
        - minio.MINIO_ENDPOINT:S3_ENDPOINT
        - name: S3_BUCKET
          value: planner-attachments
        - name: S3_REGION
          value: us-east-1
  - name: bot
    identifier: bot
    folder: /apps/bot
    package: https://github.com/diploi/component-bun#v1.3.8
    containerCommands:
      developmentStart: bun run --watch src/index.ts
    env:
      include:
        - postgres.DATABASE_URL
        - minio.*
  - name: web
    identifier: web
    folder: /apps/web
    package: https://github.com/diploi/component-bun#v1.3.8
    hosts:
      - identifier: app
        name: app
        port: 3001
    containerCommands:
      developmentStart: |
        export DEV_ALLOWED_ORIGINS="$(printf '%s' "$APP_ENDPOINT" | sed -E 's#^https?://##' | sed -E 's#/.*##')"
        bun dev
    env:
      include:
        - api.APP_ENDPOINT:API_URL
        - api.APP_INTERNAL_ENDPOINT:SERVICE_URL_API
        - name: PRIVACY_URL
          value: ''
        - name: TERMS_URL
          value: ''
addons:
  - name: PostgreSQL
    identifier: postgres
    package: https://github.com/diploi/addon-postgres#v18.3-pgvector
  - name: MinIO
    identifier: minio
    package: https://github.com/diploi/addon-minio#v2026-10-18
```

Important design points:
- All four components use `component-bun`, not `component-nextjs`.
- `web` listens on host port `3001`. `PRIVACY_URL` and `TERMS_URL` may stay empty.
- `APP_URL` for the API is the public web endpoint; `API_URL` for the API is its own public endpoint; `SERVICE_URL_API` is the internal API endpoint for web server-side requests.
- `DEV_ALLOWED_ORIGINS` must contain only the hostname (no scheme or path), derived from `APP_ENDPOINT`, so Next.js accepts the Diploi host.
- `web` does not need `postgres.*` or `minio.*`; the web app only talks to the API. Do not give it database or object-store credentials.
- The MinIO bucket name is `planner-attachments`, with S3 path-style access through the MinIO endpoint.

Do not add secrets to that YAML file. Also note: adding or changing the `development.env` block restarts the Diploi development environment and can stop your session. If that block is not already applied, you may apply the component config without changing `development` first, or warn the user before applying it. `diploi exec api` can run migrations and bucket creation without needing `development.env`.

## 3. Apply the deployment

- Apply the config with `diploi apply` or the Diploi apply tool, and wait for the components to become ready.
- If several Bun components race while installing into the shared `/app/node_modules` and produce symlink/missing-module errors, retry the apply or restart components one at a time. Do not delete `bun.lock` or switch package managers.

## 4. Configure the required secrets for the running deployment

Generate two secrets:

- `BETTER_AUTH_SECRET`: `openssl rand -base64 32`
- `APP_ENCRYPTION_KEY`: `openssl rand -base64 32`

Set them per component through Diploi's **Options / Environment** settings:

- `api`: `BETTER_AUTH_SECRET` and `APP_ENCRYPTION_KEY`
- `worker`: `APP_ENCRYPTION_KEY`
- `bot`: the same `APP_ENCRYPTION_KEY`

`APP_ENCRYPTION_KEY` must be identical on `api`, `worker`, and `bot`.

If your available tools cannot set Options values and the user needs the deployment working now, you may temporarily add those secrets as static `env` entries in `/app/diploi.yaml` (`api`: both values; `worker` and `bot`: the encryption key), then apply and verify. Treat that as a dev-only workaround: never include those values in a commit or give them to the user as the repo file. Tell the user to move them to Options, and do not run another `diploi apply` after removing the static values until Options contains them.

## 5. Initialize Postgres and MinIO

The database starts empty; migrations are not automatic with this development start command. Run the migration runner against the API container:

```bash
diploi exec api -- sh -c 'cd /app && SKIP_PRE_MIGRATION_BACKUP=1 bun packages/db/src/migrate.ts'
```

`SKIP_PRE_MIGRATION_BACKUP=1` is acceptable for this new development database. Ensure it reports `Migrations applied`.

The MinIO bucket is not created automatically. Create `planner-attachments` using the API container's S3 environment. Because `@aws-sdk/client-s3` is installed under `apps/api`, put a temporary script in the gitignored workspace, e.g. `/app/apps/api/.workspace/create-bucket.ts`:

```ts
import { S3Client, HeadBucketCommand, CreateBucketCommand } from '@aws-sdk/client-s3';

const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION || 'us-east-1',
  forcePathStyle: true,
  credentials: {
    accessKeyId: process.env.S3_ACCESS_KEY_ID!,
    secretAccessKey: process.env.S3_SECRET_ACCESS_KEY!,
  },
});

const Bucket = process.env.S3_BUCKET ?? 'planner-attachments';
try {
  await s3.send(new HeadBucketCommand({ Bucket }));
  console.log('bucket exists');
} catch {
  await s3.send(new CreateBucketCommand({ Bucket }));
  console.log('bucket created');
}
```

Run it inside the API container:

```bash
diploi exec api -- bun /app/apps/api/.workspace/create-bucket.ts
```

Delete the temporary script afterwards.

## 6. Verify end-to-end

- `diploi status` / `deployment_status`: no pending changes or problems; `api`, `worker`, `bot`, `web`, `postgres`, and `minio` are running.
- API public root returns HTTP 200 with `{"name":"It's a Plan api","status":"ok"}`.
- Web public URL redirects to `/login` and `/login` returns HTTP 200. The first Next.js compile can take 30–60 seconds; use a longer timeout.
- Check worker and bot logs for normal startup and no crash loop.
- With Playwright if available, load `/login` and `/register`, verify CSS/JS and no console errors, and test registration and login. The first registered account becomes the instance administrator (`god`); report any test credentials you create and remind the user to change the password.
- Verify `/api/auth/get-session` returns 200 after login and the session cookie is set.
- The auth cookie may use `Domain=.diploi.me` because the API and web are sibling `*.diploi.me` hosts. This works in the browser; do not narrow it without a shared custom parent domain, or SSR session reading will break.

## 7. Handoff

- Leave only the sanitized `diploi.yaml` as the repository change. Do not commit generated files, `.env` files, node_modules, or secrets.
- Do not commit or push unless the user asks. If a commit is requested, suggest: `feat: add Diploi deployment configuration`.
- Tell the user what remains manual for a fresh deployment: setting the two secrets in Diploi Options, running migrations, and creating the `planner-attachments` bucket.
