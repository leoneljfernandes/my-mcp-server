# Vercel Agent Skills + Recorte de Frontend en `my_skills` — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Recortar el dominio `frontend` de `my_skills` para conservar únicamente las 5 skills específicas del stack FastAPI + Vite/React Router (eliminando también `backup_old_version`), e incorporar `vercel-labs/agent-skills` (`vercel-composition-patterns` y `vercel-react-best-practices`) en `my-mcp-server` junto a `modern-web-guidance` sin solapamientos ni referencias rotas.

**Architecture:** El trabajo se divide en dos fases independientes por repositorio. En **Parte A (`leoneljfernandes/my_skills`)** se eliminan las 3 skills reemplazadas (`architecting-react-apps`, `optimizing-react-renders`, `vercel-index`) más `backup_old_version`, se actualizan referencias cruzadas y se adapta el arnés de tests de snippets (`generate.py`, `verified_claims.py`, `web/lint.mjs`). En **Parte B (`my-mcp-server`)** se agrega la cuarta fuente `vercel-agent-skills` pineada por SHA en `sync_skills.py` / `sources.lock.json` / `update-skills.yml`, se extiende `SkillRegistry` para descubrir `rules/*.md` y excluir `web-design-guidelines` (evitando choque con `modern-web-guidance`), y se actualiza la jerarquía de 4 fuentes en `config/roles.yaml`.

**Tech Stack:**
- `my_skills`: Markdown/YAML skills, Python 3 (`validate_skills.py`, `pytest`), Node.js (`tsc --strict`, ESLint `react-hooks`, Vitest).
- `my-mcp-server`: Python 3.14, FastMCP v4, Pydantic v2, SQLite FTS5, `uv`, `ruff`, `mypy --strict`, `pytest`, GitHub Actions.

**Spec:** Decisión de arquitectura acordada en conversación (2026-11-29):
- Conservar en `my_skills/skills/frontend/` exclusivamente: `building-axios-clients`, `routing-with-react-router`, `handling-react-errors`, `using-react-19-actions`, `choosing-ssr-or-spa`.
- Eliminar de `my_skills`: `backup_old_version/`, `skills/frontend/architecting-react-apps/`, `skills/frontend/optimizing-react-renders/`, `skills/frontend/vercel-index/`.
- Incorporar `vercel-labs/agent-skills` en `my-mcp-server` excluyendo `web-design-guidelines` para evitar solapamiento con `modern-web-guidance`.

## Global Constraints

- **Orden entre repos:** Completar y pushear **Parte A (`my_skills` → `main`)** antes de ejecutar el sync real del Paso 5 de **Parte B (`my-mcp-server`)**.
- **En `my_skills`:** `scripts/validate_skills.py`, `pytest tests/snippets/test_verified_claims.py tests/snippets/test_python_snippets.py tests/snippets/test_wave5_contracts.py` y `npm test` en `tests/snippets/web/` deben quedar verdes.
- **En `my-mcp-server`:** todas las tools MCP siguen siendo read-only (`READ_ONLY_ANNOTATIONS`); `uv run ruff check .`, `uv run mypy src scripts`, `uv run pytest` y `uv run pytest -m eval -v` deben quedar verdes al cierre de cada tarea correspondiente.
- **Identificador de la nueva fuente:** `"vercel-agent-skills"` en todo el código, lockfile, `roles.yaml` y workflows (repositorio `https://github.com/vercel-labs/agent-skills.git`, pineado por SHA de 40 caracteres como `superpowers`).
- **Prosa en español, código en inglés:** mantener reglas de precedencia e instrucciones de rol en español y nombres de símbolos Python en inglés.

## Review Focus

1. **`web-design-guidelines` en el checkout de `vercel-agent-skills`:** no aparece en `list_skills()`, ni en `search_skills()` (con o sin `role`), ni en `get_native_skill_directories()`, y `get_skill("vercel-agent-skills", "web-design-guidelines")` lanza `SkillNotFoundError` — jamás compite con `modern-web-guidance`.
2. **Archivos internos `rules/_*.md` en `vercel-agent-skills` (ej. `_sections.md`, `_template.md`):** `_discover_references` ignora cualquier archivo que comience con `_` y solo expone reglas reales (`rules/[!_]*.md` y `references/*.md`).
3. **Nombre de carpeta distinto al `name` del frontmatter en `vercel-agent-skills`** (carpeta `composition-patterns`, frontmatter `name: vercel-composition-patterns`): `get_skill("vercel-agent-skills", ...)` resuelve por `id` de frontmatter (`vercel-composition-patterns`), por slug de carpeta (`composition-patterns`) y por ruta de regla (`skills/react-best-practices/rules/<regla>.md`).
4. **Lockfile sin entrada `vercel-agent-skills` al correr `sync_skills.py` sin `--update-lock`:** falla cerrado (`ValueError` / exit `1`) nombrando `vercel-agent-skills`, sin despinear a `HEAD`.
5. **En `my_skills`, `router.tsx` importa `@/routes/product-search` tras eliminar `architecting-react-apps`:** `tests/snippets/generate.py` provee un stub tipado en `STUBS["routes/product-search.ts"]` y `web/lint.mjs` conserva la validación `eslint-plugin-react-hooks` sobre `generated/**/*.{ts,tsx}` sin depender del `eslint.config.js` eliminado.

---

## Parte A — Repositorio `my_skills` (`leoneljfernandes/my_skills`)

> Ejecutar Tasks 1 y 2 en el clon local `/home/leonel/my_skills` (no en `my-mcp-server/skills_store/my_skills/`, que es un checkout efímero administrado por `sync_skills.py`).

### Task 1: Eliminar `backup_old_version` y las 3 skills reemplazadas limpiando referencias cruzadas

**Files:**
- Delete: `backup_old_version/`
- Delete: `skills/frontend/architecting-react-apps/`
- Delete: `skills/frontend/optimizing-react-renders/`
- Delete: `skills/frontend/vercel-index/`
- Modify: `skills/frontend/building-axios-clients/SKILL.md:417`
- Modify: `skills/frontend/choosing-ssr-or-spa/SKILL.md:26,69,97,154-155`
- Modify: `skills/frontend/routing-with-react-router/SKILL.md:56`
- Modify: `skills/frontend/using-react-19-actions/SKILL.md:53`
- Modify: `skills/backend/scaffolding-fastapi-backends/SKILL.md:40,42,160`
- Modify: `skills/backend/scaffolding-fastapi-backends/references/docker.md:229`
- Modify: `skills/observability/defining-grafana-slos/SKILL.md:15`
- Modify: `skills/observability/exposing-prometheus-metrics/SKILL.md:15`
- Modify: `skills/observability/tracing-with-opentelemetry/SKILL.md:15`
- Modify: `scripts/install.sh:13,58-68`
- Modify: `README.md:11-18`

**Interfaces:**
- Produces: catálogo de `my_skills` con exactamente **18 skills** (5 en `skills/frontend/`: `building-axios-clients`, `choosing-ssr-or-spa`, `handling-react-errors`, `routing-with-react-router`, `using-react-19-actions`) y cero referencias huérfanas a las 3 skills eliminadas en `skills/`, `scripts/` y `README.md`. Task 2 y Parte B consumen este catálogo.

- [ ] **Step 1: Eliminar directorios obsoletos**

```bash
git rm -r backup_old_version \
  skills/frontend/architecting-react-apps \
  skills/frontend/optimizing-react-renders \
  skills/frontend/vercel-index
```

- [ ] **Step 2: Actualizar referencias cruzadas en las 5 skills de frontend conservadas**

  - `skills/frontend/building-axios-clients/SKILL.md`:
    - En `## Contexto y reglas`, añadir un bloque breve (4–5 líneas) preservando la frontera de arquitectura que antes vivía en `architecting-react-apps`:
      - `axios` **solo** se importa en `src/lib/http/` (nunca directo en componentes ni rutas, para no saltear los interceptors de refresh ni `toApiError`).
      - Organización por dominio en `src/features/<dominio>/` (`api.ts`, componentes/hooks internos e `index.ts` como superficie pública).
      - Las rutas (`src/routes/`) consumen cada feature a través de su `index.ts`, no importando `src/lib/http` directamente.
    - Línea 417: quitar las menciones a `(`architecting-react-apps`)` y `optimizing-react-renders le suma el React Compiler`; dejar explícito que el alias `@/` apunta a `src/` y referenciar `vercel-react-best-practices` (fuente `vercel-agent-skills`) para optimización de renders.
  - `skills/frontend/choosing-ssr-or-spa/SKILL.md`:
    - Línea 26: reemplazar `architecting-react-apps` por la estructura `src/features` + `src/lib` (sin citar la skill eliminada).
    - Línea 69: indicar cargar las skills oficiales de Vercel (`vercel-agent-skills` en el MCP o `skills.sh/vercel` para plataforma/Next.js/AI SDK).
    - Línea 97: quitar la referencia a `architecting-react-apps` dejando explícita la estructura `src/features`, `src/lib`, alias `@/` → `src/`.
    - Líneas 154-155 ("Skills relacionadas"): reemplazar `vercel-index` y `optimizing-react-renders` por `vercel-composition-patterns` y `vercel-react-best-practices` (de `vercel-agent-skills`, provistas junto a `modern-web-guidance`).
  - `skills/frontend/routing-with-react-router/SKILL.md:56`: cambiar `(la ruta de recurso del buscador de architecting-react-apps)` por `(ruta de recurso del buscador)`.
  - `skills/frontend/using-react-19-actions/SKILL.md:53`: cambiar `(ver architecting-react-apps)` por `(ver routing-with-react-router)`.

- [ ] **Step 3: Actualizar referencias cruzadas en `backend/`, `observability/`, `scripts/install.sh` y `README.md`**

  - `skills/backend/scaffolding-fastapi-backends/SKILL.md`:
    - Línea 40 y 160: reemplazar `architecting-react-apps` por `using-react-19-actions` dentro de las skills de `my_skills`, aclarando que composición y performance general de React se cubren con `vercel-agent-skills` (`vercel-composition-patterns`, `vercel-react-best-practices`) y la plataforma web con `modern-web-guidance`.
    - Línea 42 y `references/docker.md:229`: reemplazar `vercel-index` por la referencia directa a observabilidad nativa de Vercel (`custom-metrics`, `vercel-tracing`).
  - `skills/observability/{defining-grafana-slos,exposing-prometheus-metrics,tracing-with-opentelemetry}/SKILL.md:15`: reemplazar `ver vercel-index` por referencia directa a métricas/trazas/SLOs nativos de Vercel (`custom-metrics` / `vercel-tracing` en `skills.sh/vercel`).
  - `scripts/install.sh`: actualizar el comentario de línea 13 (quitar `(vercel-index incluido)`) y eliminar el bloque legacy de `vercel-index` (líneas 58-68) o mantener solo limpieza sin citar `skills/frontend/vercel-index.md`.
  - `README.md`: quitar las 3 filas eliminadas de la tabla de `frontend` y añadir una nota breve explicando que la arquitectura general de componentes React, performance de renders y plataforma web se delegan a `vercel-agent-skills` + `modern-web-guidance`.

- [ ] **Step 4: Validar estructura y ausencia de referencias colgantes**

Run:
```bash
uv run --with pyyaml python scripts/validate_skills.py
grep -rn "architecting-react-apps\|optimizing-react-renders\|vercel-index" skills/ scripts/ README.md
```
Expected:
- `validate_skills.py` imprime `18 skills revisadas, 0 con errores` y sale con código `0`.
- `grep` no devuelve coincidencias (exit `1`).

- [ ] **Step 5: Commit**

```bash
git add -A
git commit -m "refactor(frontend): keep FastAPI/SPA-specific skills and drop Vercel-covered ones"
```

---

### Task 2: Adaptar el arnés de tests de snippets en `my_skills` y publicar `main`

**Files:**
- Modify: `tests/snippets/verified_claims.py:56-62,79`
- Modify: `tests/snippets/generate.py:46-47,93-117`
- Modify: `tests/snippets/web/lint.mjs:1-72`
- Delete: `tests/snippets/web/lint-fixtures/`

**Interfaces:**
- Consumes: catálogo de 18 skills de Task 1.
- Produces: suite de `my_skills` verde (verificación de claims, generación de snippets web, `tsc --strict`, ESLint `react-hooks` y Vitest), publicada en `origin/main` lista para ser sincronizada por `my-mcp-server`.

- [ ] **Step 1: Verificar qué falla antes del ajuste del arnés**

Run:
```bash
uv run --with pytest --with pyyaml pytest tests/snippets/test_verified_claims.py -v
python3 tests/snippets/generate.py
```
Expected: FAIL en `test_verified_claims` (claims huérfanos de `architecting-react-apps` y `optimizing-react-renders`) y `LookupError` en `generate.py` al extraer `useProductSearch` / `eslint.config.js`.

- [ ] **Step 2: Limpiar `tests/snippets/verified_claims.py`**

Eliminar los 3 `Claim` pertenecientes a las skills borradas:
- `Claim("frontend/architecting-react-apps/SKILL.md", ...)` (líneas 56-58)
- `Claim("frontend/optimizing-react-renders/SKILL.md", "Verificados (test)...", ...)` (líneas 61-62)
- `Claim("frontend/optimizing-react-renders/SKILL.md", "Verificado a mano...", MANUAL)` (línea 79)

- [ ] **Step 3: Actualizar `tests/snippets/generate.py` (cubre Review Focus #5)**

- Eliminar de `TARGETS` las tuplas de `architecting-react-apps` (`routes/product-search.ts`) y `optimizing-react-renders` (`renders.tsx`).
- Eliminar las líneas 107-117 (`ARCH_HEADER`, `useProductSearch.tsx`, `eslint.config.js`).
- Añadir a `STUBS` el stub mínimo tipado que necesita `router.tsx` (`lazy: () => import("@/routes/product-search")`):
  ```python
  "routes/product-search.ts": (
      'import type { LoaderFunctionArgs } from "react-router";\n\n'
      'import { productsApi, type Product } from "@/features/products";\n\n'
      "export async function loader({ request }: LoaderFunctionArgs): Promise<Product[]> {\n"
      '  const q = new URL(request.url).searchParams.get("q")?.trim() ?? "";\n'
      "  return q ? productsApi.searchProducts(q, { signal: request.signal }) : [];\n"
      "}\n"
  ),
  ```

- [ ] **Step 4: Simplificar `tests/snippets/web/lint.mjs` y eliminar `tests/snippets/web/lint-fixtures/` (cubre Review Focus #5)**

- En `tests/snippets/web/lint.mjs`, eliminar los bloques `1) arquitectura` y `2) arquitectura sobre generated/` (que importaban `./generated/eslint.config.js` proveniente de `architecting-react-apps`), conservando intacto el bloque `3) react-hooks recommended sobre los bloques` y añadiendo una guarda mínima `if (checked < 10) problems.push(...)` para detectar generación vacía.
- Eliminar `tests/snippets/web/lint-fixtures/` con `git rm -r tests/snippets/web/lint-fixtures`.

- [ ] **Step 5: Ejecutar la suite completa de `my_skills`**

Run:
```bash
uv run --with pyyaml python scripts/validate_skills.py
uv run --with pytest --with pyyaml pytest tests/snippets/test_verified_claims.py tests/snippets/test_python_snippets.py tests/snippets/test_wave5_contracts.py -v
python3 tests/snippets/generate.py
npm --prefix tests/snippets/web test
```
Expected: todos los comandos terminan en `0` (`validate_skills.py`: 18 skills, 0 errores; `pytest`: PASS; `tsc --strict` + `lint.mjs` + `vitest`: PASS).

- [ ] **Step 6: Commit y push a `main`**

```bash
git add -A
git commit -m "test(frontend): align snippet harness with trimmed frontend skill set"
git push origin main
```

---

## Parte B — Repositorio `my-mcp-server`

> Ejecutar Tasks 3, 4 y 5 en `/home/leonel/my-mcp-server` una vez que Parte A esté pusheada a `leoneljfernandes/my_skills`.

### Task 3: Incorporar `vercel-agent-skills` en `sync_skills.py`, `sources.lock.json` y `update-skills.yml`

**Files:**
- Modify: `scripts/sync_skills.py:33-36,80,311-344`
- Modify: `config/sources.lock.json`
- Modify: `.github/workflows/update-skills.yml:56-65`
- Test: `tests/test_sync_skills.py`

**Interfaces:**
- Produces: fuente git `"vercel-agent-skills"` (`https://github.com/vercel-labs/agent-skills.git`) soportada por `sync_all`, `--source vercel-agent-skills`, `_write_lock` (pineada por SHA de 40 caracteres), `config/sources.lock.json` y el PR semanal de `.github/workflows/update-skills.yml`. Tasks 4 y 5 consumen `skills_store/vercel-agent-skills/`.

- [ ] **Step 1: Escribir tests que fallan en `tests/test_sync_skills.py` (cubre Review Focus #4)**

Agregar tests:
```python
def test_sync_all_fails_closed_when_vercel_missing_from_lock(
    tmp_path: Path, local_repo_two_commits: LocalRepo, monkeypatch: pytest.MonkeyPatch
) -> None:
    monkeypatch.setattr(
        sync_mod,
        "GIT_SOURCES",
        {**sync_mod.GIT_SOURCES, "vercel-agent-skills": local_repo_two_commits.url},
    )
    with pytest.raises(ValueError, match="vercel-agent-skills"):
        sync_mod.sync_all(
            tmp_path / "store",
            sources=["vercel-agent-skills"],
            lock={"superpowers": {"ref": local_repo_two_commits.shas[0]}},
        )


def test_update_lock_pins_vercel_agent_skills_commit_sha(
    tmp_path: Path, local_repo_two_commits: LocalRepo, monkeypatch: pytest.MonkeyPatch
) -> None:
    monkeypatch.setattr(
        sync_mod,
        "GIT_SOURCES",
        {**sync_mod.GIT_SOURCES, "vercel-agent-skills": local_repo_two_commits.url},
    )
    first_sha, second_sha = local_repo_two_commits.shas
    lock_path = tmp_path / "lock.json"
    lock_path.write_text(
        json.dumps({"vercel-agent-skills": {"ref": first_sha}}), encoding="utf-8"
    )
    rc = main(
        [
            "--skills-dir",
            str(tmp_path / "store"),
            "--lock",
            str(lock_path),
            "--source",
            "vercel-agent-skills",
            "--update-lock",
        ]
    )
    assert rc == 0
    updated = json.loads(lock_path.read_text(encoding="utf-8"))
    assert updated["vercel-agent-skills"] == {"ref": second_sha}
```

- [ ] **Step 2: Correr tests para confirmar que fallan**

Run: `uv run pytest tests/test_sync_skills.py -k "vercel" -v`
Expected: FAIL (`invalid choice: 'vercel-agent-skills'` / clave ausente).

- [ ] **Step 3: Implementar la fuente `vercel-agent-skills` en `scripts/sync_skills.py` y `.github/workflows/update-skills.yml`**

  - En `scripts/sync_skills.py`:
    - `GIT_SOURCES`: añadir `"vercel-agent-skills": "https://github.com/vercel-labs/agent-skills.git"`.
    - `ALL_SOURCES = ("superpowers", "my_skills", "modern-web-guidance", "vercel-agent-skills")`.
    - `_write_lock`: pinear `"vercel-agent-skills"` con `{"ref": str(resolved["vercel-agent-skills"]["commit"])}` (igual que `superpowers`).
    - `--source`: usar `choices=list(ALL_SOURCES)` para evitar listas duplicadas.
  - En `.github/workflows/update-skills.yml`: añadir `"vercel-agent-skills": "vercel-labs/agent-skills"` al dict `repos` del paso `Build PR body`.

- [ ] **Step 4: Verificar que pasan tests, linter y tipos**

Run:
```bash
uv run pytest tests/test_sync_skills.py -v
uv run ruff check scripts/sync_skills.py tests/test_sync_skills.py
uv run mypy scripts/sync_skills.py
```
Expected: PASS en todos los comandos.

- [ ] **Step 5: Commit**

```bash
git add scripts/sync_skills.py .github/workflows/update-skills.yml tests/test_sync_skills.py
git commit -m "feat(sync): add vercel-agent-skills pinned git source"
```

---

### Task 4: Indexar `vercel-agent-skills` en `SkillRegistry` (soporte `rules/*.md` y exclusión de `web-design-guidelines`)

**Files:**
- Modify: `src/mcp_server/models.py:9-10`
- Modify: `src/mcp_server/registry.py:329-361,421-425,464-478,729-772,923-930`
- Modify: `src/mcp_server/server.py:100-108`
- Test: `tests/conftest.py`, `tests/test_registry.py`, `tests/test_server.py`

**Interfaces:**
- Consumes: layout de `skills_store/vercel-agent-skills/skills/<dir>/{SKILL.md,rules/*.md}` de Task 3.
- Produces:
  - `SourceName = Literal["superpowers", "modern-web-guidance", "my_skills", "vercel-agent-skills"]` y `VALID_SOURCES` actualizado.
  - `_EXCLUDED_SKILL_DIRS: dict[SourceName, frozenset[str]] = {"vercel-agent-skills": frozenset({"web-design-guidelines"})}` aplicado en `_index_standard_source`, `_load_or_lookup_md` y `get_skill`.
  - `_discover_references(source_root, skill_dir)` escanea tanto `references/` como `rules/` (omitiendo archivos cuyo `name` empieza por `_`).
  - `_index_all_sources()` y `get_native_skill_directories()` incluyen `"vercel-agent-skills"`.
  - Task 5 consume esta fuente desde `config/roles.yaml`.

- [ ] **Step 1: Extender fixtures en `tests/conftest.py` y escribir tests que fallan en `tests/test_registry.py` (cubre Review Focus #1, #2 y #3)**

En `tests/conftest.py` (`sample_skills_dir`), crear:
- `vercel-agent-skills/skills/composition-patterns/SKILL.md` (`name: vercel-composition-patterns`)
- `vercel-agent-skills/skills/react-best-practices/SKILL.md` (`name: vercel-react-best-practices`)
- `vercel-agent-skills/skills/react-best-practices/rules/async-parallel.md`
- `vercel-agent-skills/skills/react-best-practices/rules/_sections.md` (archivo interno a ignorar)
- `vercel-agent-skills/skills/web-design-guidelines/SKILL.md` (`name: web-design-guidelines`, debe quedar excluida)
- Añadir `"vercel-agent-skills": {"type": "git", "commit": "1112223"}` en `.sync_meta.json`.

En `tests/test_registry.py`, agregar:
```python
def test_vercel_source_excludes_web_design_guidelines_everywhere(registry: SkillRegistry) -> None:
    vercel_skills = registry.list_skills(source="vercel-agent-skills")
    ids = {s.id for s in vercel_skills}
    assert ids == {"vercel-composition-patterns", "vercel-react-best-practices"}
    assert "web-design-guidelines" not in {h.id for h in registry.search_skills("web design guidelines")}
    with pytest.raises(SkillNotFoundError):
        registry.get_skill("vercel-agent-skills", "web-design-guidelines")
    with pytest.raises(SkillNotFoundError):
        registry.get_skill("vercel-agent-skills", "skills/web-design-guidelines/SKILL.md")


def test_vercel_discovers_rules_excluding_underscore_files_and_resolves_aliases(
    registry: SkillRegistry,
) -> None:
    rbp = next(
        s for s in registry.list_skills(source="vercel-agent-skills") if s.id == "vercel-react-best-practices"
    )
    assert "skills/react-best-practices/rules/async-parallel.md" in rbp.references
    assert all(not Path(r).name.startswith("_") for r in rbp.references)

    by_id = registry.get_skill("vercel-agent-skills", "vercel-composition-patterns")
    by_dir = registry.get_skill("vercel-agent-skills", "composition-patterns")
    assert by_id == by_dir

    rule = registry.get_skill("vercel-agent-skills", "skills/react-best-practices/rules/async-parallel.md")
    assert "Promise.all" in rule
```

- [ ] **Step 2: Correr tests para confirmar que fallan**

Run: `uv run pytest tests/test_registry.py -k "vercel" -v`
Expected: FAIL (`Unknown source 'vercel-agent-skills'`).

- [ ] **Step 3: Implementar cambios en `models.py`, `registry.py` y `server.py`**

  - `src/mcp_server/models.py`: añadir `"vercel-agent-skills"` a `SourceName` y `VALID_SOURCES`.
  - `src/mcp_server/registry.py`:
    - Definir `_EXCLUDED_SKILL_DIRS: dict[SourceName, frozenset[str]] = {"vercel-agent-skills": frozenset({"web-design-guidelines"})}` y helper `_is_excluded_path(source: SourceName, source_root: Path, path: Path) -> bool` que verifique si algún segmento relativo de `path` bajo `source_root` pertenece a `_EXCLUDED_SKILL_DIRS.get(source, frozenset())`.
    - En `_index_standard_source`: omitir cualquier `skill_md` donde `_is_excluded_path(...)` sea `True`.
    - En `_load_or_lookup_md` y `get_skill`: rechazar (retornar `None` / lanzar `SkillNotFoundError`) cualquier ruta excluida por `_is_excluded_path`.
    - En `_discover_references`: iterar `for subdir_name in ("references", "rules"):` y filtrar `not md_file.name.startswith("_")`.
    - En `_index_all_sources`: llamar a `self._index_standard_source("vercel-agent-skills")`.
    - En `get_native_skill_directories`: incluir `"vercel-agent-skills"` en la tupla de fuentes nativas (el provider de `server.py` ya degrada con elegancia si `name != dir.name`).
  - `src/mcp_server/server.py`: actualizar `instructions` de `FastMCP(...)` listando las 4 fuentes `(obra/superpowers, my_skills, vercel-agent-skills, modern-web-guidance)`.

- [ ] **Step 4: Verificar tests, tipos y lint**

Run:
```bash
uv run pytest tests/test_registry.py tests/test_server.py -v
uv run ruff check src tests
uv run mypy src scripts
```
Expected: PASS sin errores ni warnings de mypy.

- [ ] **Step 5: Commit**

```bash
git add src/mcp_server/models.py src/mcp_server/registry.py src/mcp_server/server.py tests/conftest.py tests/test_registry.py
git commit -m "feat(registry): index vercel-agent-skills with rules support and web-design-guidelines guard"
```

---

### Task 5: Actualizar `config/roles.yaml`, sincronizar lockfile real, evals y documentación

**Files:**
- Modify: `config/roles.yaml`
- Modify: `src/mcp_server/registry.py:80-94` (`DEFAULT_PRECEDENCE_RULES` sincronizado con `roles.yaml`)
- Modify: `config/sources.lock.json` (generado por `sync_skills.py --update-lock`)
- Modify: `tests/test_retrieval_evals.py`
- Modify: `README.md`
- Modify: `instructions.md`

**Interfaces:**
- Consumes: `my_skills` actualizado en `origin/main` (Parte A) y soporte `vercel-agent-skills` en `sync_skills.py` / `SkillRegistry` (Tasks 3 y 4).
- Produces: corpus sincronizado en `skills_store/`, lockfile pineado con las 4 fuentes, roles sin `missing_patterns` ni conflictos, y evals reales verdes.

- [ ] **Step 1: Actualizar `config/roles.yaml` y `DEFAULT_PRECEDENCE_RULES` en `src/mcp_server/registry.py`**

  - Actualizar `precedence_rules` (y copiar el mismo texto en `DEFAULT_PRECEDENCE_RULES`) a la jerarquía de 4 fuentes:
    1. **`obra/superpowers`** — proceso (brainstorming, planes, TDD, debugging, verificación, code review).
    2. **`modern-web-guidance`** — autoridad de plataforma web en cliente (HTML, CSS, JS de navegador, formularios nativos, accesibilidad, Core Web Vitals, seguridad cliente).
    3. **`vercel-agent-skills`** — patrones generales de React: `vercel-composition-patterns` (diseño y composición de componentes) y `vercel-react-best-practices` (waterfalls, bundle y re-renders; en SPA Vite + React Router ignorar reglas exclusivas de Next.js App Router / RSC; en Next.js aplicarlo completo).
    4. **`my_skills`** — contratos del stack propio: en cliente cubre la decisión SPA/SSR (`choosing-ssr-or-spa`) y la integración Vite SPA + FastAPI (`building-axios-clients`, `routing-with-react-router`, `handling-react-errors`, `using-react-19-actions`); en proyectos Next.js App Router no cargar skills de React Router ni `handling-react-errors` de SPA y consultar la documentación versionada del proyecto (`node_modules/next/dist/docs/` si existe); fuera del navegador es la autoridad técnica (FastAPI, PostgreSQL/SQLAlchemy/Alembic, observabilidad, testing).
  - Actualizar el desempate de **Rendimiento** para apuntar a `modern-web-guidance` (carga, prioridad, INP, long tasks) + `vercel-react-best-practices` (waterfalls, bundle y re-renders React, ignorando reglas exclusivas de Next.js/RSC cuando sea SPA Vite).
  - En `roles.supervisor.on_demand`: reemplazar `my_skills/skills/frontend/architecting-react-apps` por `vercel-agent-skills/skills/composition-patterns`.
  - En `roles.frontend`:
    - `core`: mantener solo lo agnóstico al framework (`4 superpowers` + `vercel-agent-skills/skills/composition-patterns`), moviendo `my_skills/skills/frontend/handling-react-errors` fuera de `core` para no inyectar cableado SPA (`react-router`) en proyectos Next.js y minimizar el consumo inicial de context window.
    - `on_demand`: incluir `vercel-agent-skills/skills/react-best-practices` y `my_skills/skills/frontend/*` (expande a las 5 skills conservadas: `building-axios-clients`, `choosing-ssr-or-spa`, `handling-react-errors`, `routing-with-react-router`, `using-react-19-actions`).
    - `instructions`: explicitar la bifurcación por stack — en **Vite SPA + FastAPI** cargar bajo demanda las skills de `my_skills/skills/frontend/*` y usar `vercel-react-best-practices` omitiendo reglas Next.js/RSC; en **Next.js (App Router)** usar `vercel-react-best-practices` completo + `node_modules/next/dist/docs/` (si existe) sin cargar React Router ni `handling-react-errors` de SPA; en ambos casos cargar solo los `rules/*.md` puntuales vía `get_skill` en lugar de volcar `AGENTS.md`.

- [ ] **Step 2: Agregar evals para `vercel-agent-skills` en `tests/test_retrieval_evals.py`**

Añadir a `test_search_skills_top3_retrieval`:
```python
        # vercel-agent-skills
        ("compound components boolean prop proliferation react", "vercel-agent-skills", "vercel-composition-patterns"),
        ("eliminate waterfalls bundle size rerender react", "vercel-agent-skills", "vercel-react-best-practices"),
```
Y agregar:
```python
def test_real_vercel_excludes_web_design_guidelines(real_registry: SkillRegistry) -> None:
    ids = {s.id for s in real_registry.list_skills(source="vercel-agent-skills")}
    assert {"vercel-composition-patterns", "vercel-react-best-practices"}.issubset(ids)
    assert "web-design-guidelines" not in ids
```

- [ ] **Step 3: Sincronizar el corpus real y actualizar `config/sources.lock.json`**

*(Prerrequisito: Parte A ya pusheada a `leoneljfernandes/my_skills` `main`.)*

Añadir primero un placeholder válido o ejecutar con `--update-lock` para resolver el SHA de `vercel-agent-skills` y bajar el nuevo `my_skills`:
```bash
uv run python scripts/sync_skills.py --update-lock --source my_skills --source vercel-agent-skills
```
Verificar `git diff config/sources.lock.json`: `vercel-agent-skills` debe quedar pineado a un SHA de 40 caracteres y `my_skills` en `"ref": "main"`.

- [ ] **Step 4: Actualizar `README.md` e `instructions.md`**

Documentar la 4.ª fuente (`vercel-agent-skills`, repositorio `vercel-labs/agent-skills`, exclusión de `web-design-guidelines`, soporte `rules/*.md`), la nueva tabla de precedencia de 4 capas y el conjunto recortado de 5 skills en `my_skills/skills/frontend/`.

- [ ] **Step 5: Verificación completa del servidor MCP**

Run:
```bash
uv run ruff check .
uv run mypy src scripts
uv run pytest -v
uv run pytest -m eval -v
```
Expected:
- `ruff`: 0 errores.
- `mypy`: Success, 0 issues.
- `pytest`: todos verdes (unit + integration).
- `pytest -m eval`: todos verdes, incluyendo `test_real_roles_have_no_integrity_issues` (cero `missing_patterns` tras borrar `architecting-react-apps`) y los nuevos evals de `vercel-agent-skills`.

- [ ] **Step 6: Commit**

```bash
git add config/roles.yaml config/sources.lock.json src/mcp_server/registry.py tests/test_retrieval_evals.py README.md instructions.md
git commit -m "feat(roles): wire vercel-agent-skills alongside trimmed my_skills frontend"
```
