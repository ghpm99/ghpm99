# Biblioteca de CI compartilhada (`ghpm99/ghpm99`)

Workflows reutilizáveis (`workflow_call`) usados por **todos** os projetos. Cada
projeto referencia daqui com um _caller_ curto; corrigir a lógica é um commit
**aqui** + mover a tag móvel `@v1` — todos os projetos pegam a versão nova no
próximo run.

> **Por que aqui:** este é o repo de perfil (`ghpm99/ghpm99`), **público**.
> Reusable workflows podem morar em qualquer repo. Como é público, callers
> privados conseguem usar sem ligar nenhum toggle de acesso. **Nunca** coloque
> valor de secret literal nestes arquivos — secrets vêm do caller via
> `${{ secrets.* }}`/`inputs`.

## Convenção de versão dos workflows

Referencie sempre pela **tag móvel de major** (`@v1`). Avance-a quando publicar
uma correção compatível:

```bash
git tag -f v1 && git push -f origin v1
```

Para mudanças incompatíveis nos inputs, crie `v2` e migre os callers aos poucos.

---

## `auto-tag.yml` — versionamento automático (bala de prata)

Calcula a próxima versão a partir dos Conventional Commits desde a última tag,
cria a tag anotada e (opcional) publica a GitHub Release com notas + artefatos.

| Bump | Gatilho |
|------|---------|
| major | `tipo!:` no assunto **ou** `BREAKING CHANGE:` no corpo |
| minor | `feat:` |
| patch | `fix` / `refactor` / `perf` / `docs` / `test` / `build` / `chore` / … |
| nenhum | nenhum commit convencional → não cria tag |

Esquemas (`version-scheme`):

- `calver4` (default): `vAA.GRANDE.PEQUENA.CORREÇÃO`. `AA` = ano de 2 dígitos
  (do **corte**, via `date +%y`); a virada de ano vira `vAA.0.0.0` e zera o
  resto. Primeira tag: `vAA.0.0.0`.
- `semver`: `vMAJOR.MINOR.PATCH`. Primeira tag: `v0.1.0`.

| input | default | descrição |
|-------|---------|-----------|
| `version-scheme` | `calver4` | `calver4` ou `semver` |
| `create-release` | `true` | cria a GitHub Release com notas agrupadas |
| `dry-run` | `false` | só calcula e mostra a próxima versão no summary; não cria nada |
| `artifacts` | `""` | glob de arquivos a anexar na release |
| `artifact-name` | `""` | nome de um `upload-artifact` a baixar para `./_artifacts` antes da release |

> **`semver` para apps com updater:** se o app compara versão em runtime (ex.: o
> updater do KuraNAS faz parse da tag), garanta que o parser aceita o formato
> escolhido. O updater do KuraNAS já aceita 4 segmentos (`calver4`).

### Preview na develop (dry-run)

```yaml
on: { push: { branches: [develop] }, pull_request: { branches: [develop] } }
jobs:
  preview:
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@v1
    with:
      version-scheme: calver4
      dry-run: true
```

Outputs: `released` (bool), `tag`.

### Caller mínimo (sem build — backend/serviço)

```yaml
# .github/workflows/auto-tag.yml
name: Auto Tag
on:
  push:
    branches: [main]
concurrency:
  group: auto-tag
  cancel-in-progress: false
jobs:
  tag:
    permissions:
      contents: write          # obrigatório: criar tag + release
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@v1
    with:
      version-scheme: calver4
      create-release: true
```

### Caller com artefatos (ex.: KuraNAS)

Builde nos jobs do caller (específicos da linguagem), faça `upload-artifact`, e
chame o reusable num job que `needs:` os builds:

```yaml
jobs:
  build-linux:   { ... , steps: [ ..., uses: actions/upload-artifact@v4 with: { name: dist, path: out/* } ] }
  release:
    needs: [build-linux]
    permissions: { contents: write }
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@v1
    with:
      version-scheme: calver4
      artifact-name: dist
      artifacts: "_artifacts/**"
```

---

## `quality-python.yml` — quality gate Python/Django

black + isort + flake8 + bandit + pip-audit + `manage.py check` +
`makemigrations --check` + suíte de testes com Postgres de serviço.

Principais inputs: `python-version`, `requirements`, `settings-module`,
`postgres-db`, `secret-key`, `pip-audit-ignore` (IDs separados por espaço),
`bandit-args`, `test-command`, `extra-env` (KEY=VALUE por linha).

```yaml
# .github/workflows/ci.yml
name: Backend CI
on:
  push:
    branches: ["**"]
  pull_request:
jobs:
  quality:
    uses: ghpm99/ghpm99/.github/workflows/quality-python.yml@v1
    with:
      python-version: "3.13"
      settings-module: kawori.settings.test
      pip-audit-ignore: PYSEC-2025-183
      extra-env: |
        BASE_URL=http://localhost:8000
        BASE_URL_FRONTEND=http://localhost:3000
```

---

## `quality-node.yml` — quality gate Node/React/Next

yarn/npm/pnpm; cada comando é opcional (vazio = pula). Inputs: `node-version`,
`package-manager`, `working-directory`, `install-command`, `format-command`,
`lint-command`, `typecheck-command`, `test-command`, `build-command`.

```yaml
jobs:
  quality:
    uses: ghpm99/ghpm99/.github/workflows/quality-node.yml@v1
    with:
      format-command: yarn format:check
      lint-command: yarn lint
      typecheck-command: yarn compile
      test-command: yarn coverage
      build-command: yarn build
```

## `quality-android.yml` — quality gate Android/Gradle

Inputs: `java-version` (default 17), `working-directory`, `gradle-tasks`
(default `test assembleDebug`).

```yaml
jobs:
  quality:
    uses: ghpm99/ghpm99/.github/workflows/quality-android.yml@v1
    with:
      gradle-tasks: "test assembleDebug"
```

## Roadmap

- [x] `auto-tag.yml` (+ dry-run)
- [x] `quality-python.yml`
- [x] `quality-node.yml`
- [x] `quality-android.yml`
- [ ] `quality-go.yml` (KuraNAS ainda usa o gate próprio em `quality.yml`)
