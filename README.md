# shared-gha-stackless

GitHub Actions reutilizables para los proyectos Node/Next.js que se despliegan en **Coolify**
con imágenes de **GHCR**. Coolify nunca construye: CI construye, publica y le avisa a Coolify
que haga pull.

```
PR ──────────────► ci.yml       node-ci + image-smoke
merge a main ────► staging.yml  node-ci → smoke → ghcr …/web:staging + :<sha> → Coolify staging
pre-release RC ──► release.yml  node-ci → smoke → ghcr …/web:vX.Y.Z + :latest → release vX.Y.Z
                                → Coolify producción → espera → health check
```

`latest` es **solo** de producción y solo lo mueve un release. La app de staging en Coolify hace
pull de `:staging`; la de producción, de `:latest`.

## Uso

Cada proyecto tiene tres archivos cortos en `.github/workflows/`. El trigger, la concurrencia y
los permisos del token van en el consumidor (GitHub no los hereda). Apunta siempre a `@v1`.

### `ci.yml`

```yaml
name: CI

on:
  pull_request:

concurrency:
  group: ci-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  verify:
    uses: juancadavidc/shared-gha-stackless/.github/workflows/node-ci.yml@v1

  smoke:
    uses: juancadavidc/shared-gha-stackless/.github/workflows/image-smoke.yml@v1
    with:
      dockerfile: docker/Dockerfile
      health-paths: /api/health /api/health/db
      env: |
        BETTER_AUTH_SECRET=ci-secret-ci-secret-ci-secret-0000
        BETTER_AUTH_URL=http://localhost:3000
```

### `staging.yml`

```yaml
name: Staging

on:
  push:
    branches: [main]

# Un merge nuevo reemplaza al anterior: solo se publica y despliega el último.
concurrency:
  group: staging
  cancel-in-progress: true

jobs:
  staging:
    permissions:
      contents: read
      packages: write
    uses: juancadavidc/shared-gha-stackless/.github/workflows/staging.yml@v1
    with:
      dockerfile: docker/Dockerfile
      build-args: NEXT_PUBLIC_GA_ID=${{ vars.NEXT_PUBLIC_GA_ID }}
    secrets: inherit
```

### `release.yml`

```yaml
name: Release a producción

on:
  release:
    types: [prereleased]
  workflow_dispatch:
    inputs:
      tag:
        description: Tag del pre-release a promover (p. ej. v1.0.0-rc.1)
        required: true

# Un release a la vez; nunca se cancela uno a medio desplegar.
concurrency:
  group: release-produccion
  cancel-in-progress: false

jobs:
  release:
    permissions:
      contents: write
      packages: write
    uses: juancadavidc/shared-gha-stackless/.github/workflows/release.yml@v1
    with:
      tag: ${{ github.event.release.tag_name || inputs.tag }}
      dockerfile: docker/Dockerfile
      build-args: NEXT_PUBLIC_GA_ID=${{ vars.NEXT_PUBLIC_GA_ID }}
    secrets: inherit
```

Para sacar un release: publica en GitHub un **pre-release** con tag `vX.Y.Z-rc.N` sobre un commit
de main (`gh release create v1.2.0-rc.1 --prerelease --target main --generate-notes`), o lanza
`release.yml` a mano con ese tag.

## Secretos, variables y environments del consumidor

| Nombre | Tipo | Dónde | Para qué |
|--------|------|-------|----------|
| `COOLIFY_TOKEN` | secret | repo | Token de la API de Coolify |
| `COOLIFY_WEBHOOK_URL` | secret | repo | Webhook de deploy de la app de **staging** |
| `COOLIFY_PROD_WEBHOOK_URL` | secret | environment `production` | Webhook de deploy de la app de **producción** |
| `NEXT_PUBLIC_GA_ID` | variable | repo | Measurement ID de GA4 (no es secreta; se hornea en build) |
| `STAGING_URL` / `PRODUCTION_URL` | variable | repo o environment | URL pública del environment; `PRODUCTION_URL` habilita el health check del release |
| `CI_RUNNER` | variable | repo | Etiqueta del runner de todos los jobs (p. ej. `home-pc`); sin ella, `ubuntu-latest` |

- Sin `COOLIFY_WEBHOOK_URL`/`COOLIFY_TOKEN`, staging publica la imagen y avisa sin fallar (repo
  recién creado, aún sin app en Coolify). En producción faltar un secreto **falla**.
- El environment `production` puede exigir aprobación manual antes del deploy
  (Settings → Environments → Required reviewers). `staging` se crea solo en el primer deploy.
- El job de deploy corre en el environment del consumidor, así que ve sus secrets y variables
  de repo **y** de environment (`COOLIFY_PROD_WEBHOOK_URL`, `PRODUCTION_URL`). Lo que va en
  `with:` (como `build-args`) se evalúa en el job del consumidor, que no tiene environment:
  ahí solo hay variables de repo.

### Runner

Todos los bloques y flujos aceptan `runs-on` y eligen el runner con
`inputs.runs-on || vars.CI_RUNNER || 'ubuntu-latest'`. Para mandar el CI de un repo **privado** a
runners self-hosted basta con la variable del repo:

```bash
gh variable set CI_RUNNER --repo <owner>/<repo> --body home-pc    # y delete para volver
```

En repos públicos no: los minutos de GitHub ya son gratis y un PR desde un fork correría en el
runner. Los runners del PC de la casa están en `home-runners`.

## Catálogo

### Bloques

**`node-ci.yml`** — verificación por convención de scripts. Corre, en este orden, los que existan
en `package.json`: `lint`, `typecheck`, `brand-lint`, `check-migrations <base>`, `db:migrate`,
`test`, `build`. El gestor sale del lockfile (`pnpm-lock.yaml` o `package-lock.json`).
`check-migrations` recibe `origin/<base>` en un PR y el commit previo en un push.

| Input | Default | |
|-------|---------|--|
| `working-directory` | `.` | Carpeta del `package.json` |
| `node-version-file` | `.nvmrc` | Relativo a la raíz; si no existe se usa `node-version` |
| `node-version` | — | Gana sobre el archivo; sin ninguno, `22` |
| `postgres` | `true` | Postgres 17 efímero; exporta `DATABASE_URL=postgres://ci:ci@localhost:5432/ci` |
| `env` | — | Líneas `KEY=VAL` no secretas (pueden pisar `DATABASE_URL`) |
| `ref` | evento | Commit a verificar |
| `skip-scripts` | — | Scripts de la convención que no se corren |

**`image-smoke.yml`** — construye la imagen sin publicarla, la arranca con red del host y exige 2xx
en cada ruta. Inputs: `context` (`.`), `dockerfile` (`<context>/Dockerfile`), `build-args`, `env`,
`health-paths` (`/api/health`), `port` (`3000`), `postgres` (`true`, con el mismo `DATABASE_URL`),
`ref`.

**`compose-ci.yml`** — levanta un stack de docker compose y exige que cada servicio con
healthcheck llegue a `healthy` (`docker compose up -d --wait`). Copia `env-file` a `.env` junto al
compose file (falla si no existe), corre `test-command` con el stack arriba y siempre hace
`down -v`. Si falla imprime `docker compose ps` y los últimos 200 renglones de logs.

```yaml
jobs:
  stack:
    uses: juancadavidc/shared-gha-stackless/.github/workflows/compose-ci.yml@v1
    with:
      compose-file: docker-compose.yml
      test-command: curl -fsS http://localhost:8080/health
```

| Input | Default | |
|-------|---------|--|
| `runs-on` | — | Igual que `image-smoke`: vacío usa `vars.CI_RUNNER`, y si no, `ubuntu-latest` |
| `compose-file` | `docker-compose.yml` | Archivo compose |
| `env-file` | `.env.example` | Se copia a `.env` junto al compose file |
| `timeout-seconds` | `300` | Espera máxima a `healthy` |
| `test-command` | — | Comando con el stack arriba; vacío = ninguno |
| `ref` | evento | Commit a verificar |

**`images-plan.yml`** — (interno de `staging`/`release`) normaliza `images` en una matriz y valida
las claves. Outputs: `images`, `smoke-images`, `has-smoke`, `names`.

**`docker-publish.yml`** — build + push a `ghcr.io/<owner>/<repo>/<service>` (en minúsculas) con
cada tag de `tags`. Usa el `GITHUB_TOKEN`: el job que llama necesita `packages: write`. Inputs:
`context`, `dockerfile`, `service` (`web`), `tags` (requerido), `build-args`, `ref`.
Output: `image`.

**`coolify-deploy.yml`** — POST al webhook (Coolify 4.x), espera opcional al estado final del
deployment y health check. Inputs: `environment` (`staging`; `production` usa
`COOLIFY_PROD_WEBHOOK_URL`), `environment-url` (por defecto `vars.PRODUCTION_URL` o
`vars.STAGING_URL`), `require-secrets` (`false`), `wait` (`false`), `health-path`
(`/api/health`), `health-expect` (texto que debe traer la respuesta). El health check solo
corre con `wait` y una URL.

### Flujos

**`staging.yml`** y **`release.yml`** componen los bloques. Aceptan los inputs de `node-ci`
(`ci-env` en vez de `env`), de `image-smoke` con prefijo `smoke-` (`smoke: false` lo apaga), de la
imagen (`context`, `dockerfile`, `service`, `build-args`) y del deploy (`staging-url`;
`production-url`, `health-path`, `health-expect`). `release.yml` además requiere `tag`.

`release.yml` además acepta `deploy` (`true`): con `false` publica las imágenes y crea el release
pero no redespliega producción (útil mientras no existe la app de producción).

#### Monorepos: varias imágenes con `images`

Con el input `images` (arreglo JSON), `staging.yml` y `release.yml` hacen CI, smoke y publicación
**por imagen** y un solo redeploy al final. Sin `images` hay una única imagen armada con los inputs
sueltos (`service`, `context`, …), así que los consumidores de una imagen no cambian nada.

Cada elemento acepta estas claves; las que falten salen del input suelto del mismo nombre:

| Clave | Equivale a |
|-------|-----------|
| `service` | `service` (obligatoria y única: nombre de la imagen, `ghcr.io/<owner>/<repo>/<service>`) |
| `context`, `dockerfile`, `build-args` | igual que el input suelto |
| `working-directory`, `node-version-file`, `node-version`, `postgres`, `skip-scripts` | `node-ci` de esa imagen |
| `ci-env` | `ci-env` (env de `node-ci`) |
| `smoke` | `false` omite el smoke de esa imagen (workers/consumers sin HTTP) |
| `smoke-env`, `smoke-health-paths`, `smoke-port` | igual que el input suelto |

```yaml
    with:
      node-version: "24"            # por omisión de todas las imágenes
      images: |
        [
          { "service": "web", "context": "./web", "working-directory": "web",
            "build-args": "NEXT_PUBLIC_X=${{ vars.NEXT_PUBLIC_X }}",
            "smoke-env": "SECRET=fake\nOTRA=fake" },
          { "service": "worker", "context": "./worker", "working-directory": "worker",
            "postgres": false, "smoke": false }
        ]
```

- Los valores multilínea (`env`, `build-args`) llevan `\n` dentro del JSON.
- Claves desconocidas, `service` repetido o inválido, o tipos incorrectos fallan en el job
  `plan` con un mensaje claro (typos no pasan en silencio).
- Todas las imágenes comparten tags: `:staging` + `:<sha>` en staging, `:vX.Y.Z` + `:latest` en
  release. Si una sola falla en CI, smoke o publicación, no se despliega.
- Cada entrada corre su propio `node-ci`: dos imágenes con el mismo `working-directory` corren
  su CI dos veces.
- Los valores de `images` viajan como output de un job y GitHub **descarta** (con un warning
  `Skip output ... may contain secret`) los outputs que contengan algo que parezca secreto, como la
  contraseña de una URL con credenciales (`postgres://user:pass@host`). Si falta la matriz, revisa
  eso; las env de mentira de `images` no deben llevar URLs con credenciales.
- Los `${{ vars.X }}` dentro del JSON se interpolan antes de parsearlo: un valor con comillas o
  saltos de línea rompería el JSON (úsalos solo con valores simples).
- Los nombres de los jobs cambian a `CI <service>`, `Smoke <service>` y `Publicar <service>`.

Para casos que esto no cubre, sigue siendo posible llamar `docker-publish` y `coolify-deploy`
directamente desde el caller.

## Desarrollo de este repo

- `self-test.yml` corre actionlint y los bloques contra `tests/fixtures/`.
  Localmente: `docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:1.7.7`.
- Versionado semver **automático** (`version.yml`). Cuando `self-test` pasa sobre un push a
  main, los commits desde el último `vX.Y.Z` deciden el salto según
  [conventional commits](https://www.conventionalcommits.org/):

  | Commit | Salto |
  |---|---|
  | `feat!:`, `fix(x)!:` o `BREAKING CHANGE:` en el cuerpo | major |
  | `feat:` | minor |
  | `fix:`, `perf:` | patch |
  | `docs`, `chore`, `ci`, `test`, `refactor`… | ninguno |

  Crea el tag `vX.Y.Z` con su release y mueve el major (`v1`) al mismo commit. Un cambio
  incompatible abre `v2`; `v1` no se mueve a él. Los commits de merge se ignoran: cuenta el
  tipo de los commits del PR.
