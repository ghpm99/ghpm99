# Biblioteca de CI compartilhada (`ghpm99/ghpm99`)

Workflows reutilizáveis (`workflow_call`) **e composite actions** (blocos de
step) usados por **todos** os projetos. Cada projeto referencia daqui com um
_caller_ curto, fixado pelo SHA de um commit deste repo. Corrigir a lógica é um
commit **aqui** e, depois do push, trocar o SHA nos callers. O `auto-tag.yml`
consome as composite actions deste repo também por SHA, que aponta um commit
anterior ao dele (o próprio commit não pode se referenciar).

> **Por que aqui:** este é o repo de perfil (`ghpm99/ghpm99`), **público**.
> Reusable workflows podem morar em qualquer repo. Como é público, callers
> privados conseguem usar sem ligar nenhum toggle de acesso. **Nunca** coloque
> valor de secret literal nestes arquivos — secrets vêm do caller via
> `${{ secrets.* }}`/`inputs`.

## Convenção de versão dos workflows

Referencie pelo **SHA completo** do commit, nunca pela tag. As tags `v1` e `v2`
são móveis (`git tag -f`), então quem tem push aqui troca o código que roda em
todos os callers sem que nenhum deles mude uma linha. Com o SHA, a troca só
acontece quando o caller aceita o diff:

```yaml
uses: ghpm99/ghpm99/.github/workflows/quality-python.yml@<sha de 40 caracteres>
```

As linhas continuam existindo como marco de contrato:

- **`v2` — atual.** `auto-tag.yml` composável + as composite actions
  (`calcular-versao` / `criar-tag` / `gerar-notas` / `limpar-releases`).
- **`v1` — legado, congelado.** `auto-tag.yml` monolítico (scripts inline, sem
  composite actions). Não recebe mais mudanças.

Mudança **incompatível de inputs** abre a próxima linha (`v3`); os callers
migram trocando o SHA.

Dentro deste repo vale a mesma regra: actions de terceiros são fixadas por SHA
(o Dependabot abre o PR de atualização na `main`), e as ferramentas que os
workflows instalam (`pip`, `black`, `isort`, `flake8`, `bandit`, `pip-audit`)
têm a versão fixada no `env` do `quality-python.yml`. Os jobs de qualidade rodam
com `contents: read` e checkout sem credencial persistida; só o `auto-tag.yml`
pede `contents: write`, porque empurra a tag.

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
| `manter-releases` | `5` | depois da release, mantém só as N releases e tags mais recentes do trilho (`0` desliga) |

> **`semver` para apps com updater:** se o app compara versão em runtime (ex.: o
> updater do KuraNAS faz parse da tag), garanta que o parser aceita o formato
> escolhido. O updater do KuraNAS já aceita 4 segmentos (`calver4`).

### Preview na develop (dry-run)

```yaml
on: { push: { branches: [develop] }, pull_request: { branches: [develop] } }
jobs:
  preview:
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@<sha>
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
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@<sha>
    with:
      version-scheme: calver4
      create-release: true
```

### Caller com artefatos (ex.: KuraNAS)

Builde nos jobs do caller (específicos da linguagem), faça `upload-artifact`, e
chame o reusable num job que `needs:` os builds:

```yaml
jobs:
  build-linux:   { ... , steps: [ ..., uses: actions/upload-artifact@<sha> with: { name: dist, path: out/* } ] }
  release:
    needs: [build-linux]
    permissions: { contents: write }
    uses: ghpm99/ghpm99/.github/workflows/auto-tag.yml@<sha>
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

O `auto-tag.yml` acima é só a **composição turnkey** destas quatro actions. Quem
precisa intercalar o build entre o cálculo da versão e a release chama elas
direto, num job próprio. Todas rodam no runner/checkout do caller, então exigem
`actions/checkout@v4` com `fetch-depth: 0` (histórico + tags).

| Action | Faz | Inputs | Outputs |
|--------|-----|--------|---------|
| `calcular-versao` | Calcula a próxima versão dos Conventional Commits. **Não cria nada.** | `version-scheme` (`calver4`/`semver`) | `released`, `tag`, `bump`, `last-tag` |
| `criar-tag` | Cria e empurra a tag anotada no HEAD. | `tag` (obrig.), `message` | — |
| `gerar-notas` | Gera o arquivo Markdown de notas agrupadas. | `tag` (obrig.), `last-tag` | `notes-path` |
| `limpar-releases` | Mantém só as N releases (por data de criação) e N tags (por data) mais recentes do trilho; preserva a tag de toda release mantida. Chamar **depois** da release. | `manter` (default `5`; `<= 0` desliga), `tag-prefix`, `token` | — |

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
      - uses: actions/checkout@<sha>
        with: { fetch-depth: 0 }
      - id: ver
        uses: ghpm99/ghpm99/.github/actions/calcular-versao@<sha>
        with: { version-scheme: calver4 }

  build:
    needs: version
    if: needs.version.outputs.released == 'true'
    # ... builda usando ${{ needs.version.outputs.tag }} e faz upload-artifact

  release:
    needs: [version, build]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
        with: { fetch-depth: 0 }
      - uses: actions/download-artifact@<sha>   # baixa os zips do build
      - uses: ghpm99/ghpm99/.github/actions/criar-tag@<sha>
        with: { tag: '${{ needs.version.outputs.tag }}' }
      - id: notes
        uses: ghpm99/ghpm99/.github/actions/gerar-notas@<sha>
        with:
          tag: '${{ needs.version.outputs.tag }}'
          last-tag: '${{ needs.version.outputs.last_tag }}'
      - uses: softprops/action-gh-release@<sha>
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
    uses: ghpm99/ghpm99/.github/workflows/quality-python.yml@<sha>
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
    uses: ghpm99/ghpm99/.github/workflows/quality-node.yml@<sha>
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
    uses: ghpm99/ghpm99/.github/workflows/quality-android.yml@<sha>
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
