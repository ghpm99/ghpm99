# Biblioteca de CI compartilhada (`ghpm99/ghpm99`)

Workflows reutilizáveis (`workflow_call`) **e composite actions** (blocos de
step) usados por **todos** os projetos. Cada projeto referencia daqui com um
_caller_ curto; corrigir a lógica é um commit **aqui** + mover a tag móvel da
linha de major atual — os projetos daquela linha pegam a versão nova no próximo
run. Os workflows e as actions versionam juntos sob a **mesma** tag (o
`auto-tag.yml@v2` consome as actions deste repo por `@v2`), então mova a tag só
com tudo consistente.

> **Por que aqui:** este é o repo de perfil (`ghpm99/ghpm99`), **público**.
> Reusable workflows podem morar em qualquer repo. Como é público, callers
> privados conseguem usar sem ligar nenhum toggle de acesso. **Nunca** coloque
> valor de secret literal nestes arquivos — secrets vêm do caller via
> `${{ secrets.* }}`/`inputs`.

## Convenção de versão dos workflows

Referencie pela **tag móvel de major**. Linhas existentes:

- **`@v2` — atual.** `auto-tag.yml` composável + as composite actions
  (`calcular-versao` / `criar-tag` / `gerar-notas`). É o que projetos novos e
  recém-migrados usam.
- **`@v1` — legado, congelado.** `auto-tag.yml` monolítico (scripts inline, sem
  composite actions). Mantida intacta pros projetos ainda não migrados; **não
  recebe mais mudanças**. Migre cada projeto para `@v2` conforme a necessidade —
  o contrato (inputs/outputs) é o mesmo, então é só trocar o `@v1` por `@v2`.

Avance a tag da linha atual para publicar uma **correção compatível**:

```bash
git tag -f v2 && git push -f origin v2
```

Para mudança **incompatível de inputs**, crie a próxima major (`v3`) e migre os
callers aos poucos.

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
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@v2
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
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@v2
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
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@v2
    with:
      version-scheme: calver4
      artifact-name: dist
      artifacts: "_artifacts/**"
```

> **Limitação:** este reusable calcula a versão **dentro** do job de release, ou
> seja, **depois** dos builds. Serve quando o build não precisa saber a versão.
> Se o build precisa embutir a versão (ex.: KuraNAS injeta a tag no manifest dos
> apps e no `-ldflags` do Go), use as **composite actions** abaixo, que deixam
> você controlar a ordem `versão → build → tag → release` num run só.

---

## Composite actions (blocos de step) — `.github/actions/*`

O `auto-tag.yml` acima é só a **composição turnkey** destas três actions. Quem
precisa intercalar o build entre o cálculo da versão e a release chama elas
direto, num job próprio. Todas rodam no runner/checkout do caller, então exigem
`actions/checkout@v4` com `fetch-depth: 0` (histórico + tags).

| Action | Faz | Inputs | Outputs |
|--------|-----|--------|---------|
| `calcular-versao` | Calcula a próxima versão dos Conventional Commits. **Não cria nada.** | `version-scheme` (`calver4`/`semver`) | `released`, `tag`, `bump`, `last-tag` |
| `criar-tag` | Cria e empurra a tag anotada no HEAD. | `tag` (obrig.), `message` | — |
| `gerar-notas` | Gera o arquivo Markdown de notas agrupadas. | `tag` (obrig.), `last-tag` | `notes-path` |

A GitHub Release em si é o `softprops/action-gh-release@v2`, chamado direto pelo
caller com `body_path: ${{ steps.<id>.outputs.notes-path }}`.

### Caller que precisa da versão no build (ex.: KuraNAS)

```yaml
on: { push: { branches: [main] } }
permissions: { contents: write }
jobs:
  version:
    runs-on: ubuntu-latest
    outputs:
      released: ${{ steps.ver.outputs.released }}
      tag: ${{ steps.ver.outputs.tag }}
      last_tag: ${{ steps.ver.outputs.last-tag }}
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - id: ver
        uses: ghpm99/ghpm99/.github/actions/calcular-versao@v2
        with: { version-scheme: calver4 }

  build:
    needs: version
    if: needs.version.outputs.released == 'true'
    # ... builda usando ${{ needs.version.outputs.tag }} e faz upload-artifact

  release:
    needs: [version, build]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/download-artifact@v4   # baixa os zips do build
      - uses: ghpm99/ghpm99/.github/actions/criar-tag@v2
        with: { tag: '${{ needs.version.outputs.tag }}' }
      - id: notes
        uses: ghpm99/ghpm99/.github/actions/gerar-notas@v2
        with:
          tag: '${{ needs.version.outputs.tag }}'
          last-tag: '${{ needs.version.outputs.last_tag }}'
      - uses: softprops/action-gh-release@v2
        with:
          tag_name: '${{ needs.version.outputs.tag }}'
          body_path: '${{ steps.notes.outputs.notes-path }}'
          files: '*.zip'
        env: { GITHUB_TOKEN: '${{ secrets.GITHUB_TOKEN }}' }
```

Bônus: a tag só nasce no job `release`, **depois** dos gates e builds passarem —
nada de tag órfã apontando para um commit que não buildou.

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
    uses: ghpm99/ghpm99/.github/workflows/quality-python.yml@v2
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
    uses: ghpm99/ghpm99/.github/workflows/quality-node.yml@v2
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
    uses: ghpm99/ghpm99/.github/workflows/quality-android.yml@v2
    with:
      gradle-tasks: "test assembleDebug"
```

## Roadmap

- [x] composite actions `calcular-versao` / `criar-tag` / `gerar-notas`
- [x] `auto-tag.yml` (+ dry-run)
- [x] `quality-python.yml`
- [x] `quality-node.yml`
- [x] `quality-android.yml`
- [ ] `quality-go.yml` (KuraNAS ainda usa o gate próprio em `quality.yml`)
