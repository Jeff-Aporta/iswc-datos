# AGENTS.md — Datos ISWC

Punto de entrada para cualquier agente. LIB (plugin) de web components sobre el kit **iswc-base**, creada con
`create-iswc-lib` (estándar **iswc-foundation**): misma estructura, mismas tareas y mismas reglas que las apps iswc.

> Una LIB no tiene shell propio: se consume desde otra app (`iswcLoader.loadPlugin` o importando su registrador
> `dist/cdn/<prefijo>Loader.min.mjs`). Sus componentes se declaran en `src/js/kit-tags.ts` (`APP_TAGS` + `RUTAS`).

## Antes de tocar código

0. [`docs/README.md`](docs/README.md): el índice de la documentación del repo (y su visor en
   [`docs/index.html`](docs/index.html)). El material de los agentes está en [`agents/`](agents/README.md).
1. [`specs/README.md`](specs/README.md) → [`specs/especificar-what.md`](specs/especificar-what.md).
   Componentes del kit disponibles: [`specs/iswc/kit/catalog.md`](specs/iswc/kit/catalog.md) (no reinventes ninguno).
2. La spec fundación del área (`specs/foundation/NN-*.md`).
3. La skill de la tarea en [`specs/iswc/`](specs/iswc/README.md) (componente, demo, vista, pin).

## Comandos

```bash
deno install                 # dependencias (npm: por deno.json; sin package.json)
deno task icons              # íconos usados (+ extra de dl.js) → assets/iconify/<set>/<n>.svg (va dentro de build)
deno task build              # icons + src/ + view/ → dist/cdn/ (SCSS, ?v=<hash>, registrador, plugin.json)
deno task dev                # build en vigilancia
deno task serve              # http://127.0.0.1:4300/
deno task check              # typecheck
deno task test:all           # build → check → pin → test:health → test:e2e (cooldown x600)
deno task pin                # inventario de pines (un SHA, sin refs mutables)
deno task pin --nuevo=<sha40|ultimo> && deno task vendor:ISWC   # subir el kit
deno task sync:entregable    # solo si existe el par _entregable: gate en verde → copia
```

## Reglas duras

1. Vanilla + Web Components, Deno. Cero React/MUI/JSX/Babel, cero bundler en runtime.
2. UI con el kit (`iswc-*`): no reinventar botones, campos, diálogos, tablas, toasts, iconos ni formatos.
3. Colores solo por tokens `--iswc-*`; estilos en `.scss` hermano del componente.
4. Cada componente: `.ts` + `.scss` + `.md` + `.json`, registrado UNA vez en `src/js/kit-tags.ts` y en
   `view/demo/manifest.json`.
5. Tipos con Zod en `src/js/consts/schemas/*.schemas.ts`; datos externos se parsean, nunca `as`.
6. Pines fijos: un SHA de 40 hex del kit en toda la LIB; tools vendorizadas al mismo SHA. Nunca `@main`.
7. `src/vendor/` no se edita: se cambia en el kit y se re-vendoriza (`deno task vendor:ISWC`).
8. Specs WHAT primero; pruebas de caja negra en `tests/` con el formato común del kit.
9. Íconos: `<iswc-icon icon="set:nombre">` con el id literal; viven en `assets/` (no se piden a mano a la
   API). Un id armado en ejecución va en `extra` de `assets/dl.js`. Detalle: `10-iconos.md` del estándar.
10. Hecho = `deno task test:all` en verde.

## Layout

```
iswc-datos/
├── index.html                  ← la demo (shell del kit + catálogo de la LIB)
├── deno.json · tsconfig.json   ← `iswc.host`: dónde se publica la LIB
├── assets/                     ← dl.js (rutas) · iconify/<set>/<n>.svg
├── src/
│   ├── js/
│   │   ├── iswc.ts             ← pin canónico del kit
│   │   ├── kit-tags.ts         ← REGISTRO ÚNICO de tags (kit, app, vistas) + RUTAS
│   │   ├── boot.ts             ← tema antes del primer pintado (script plano)
│   │   ├── base/               ← componente.ts, zod.ts, props-registro.ts
│   │   ├── consts/schemas/     ← *.schemas.ts (Zod; los tipos salen de aquí)
│   │   └── components/iswdt/   ← componentes del plugin (por dominio)
│   ├── styles/                 ← _tokens.scss, _mixins.scss, app.scss
│   ├── utils/build.ts          ← build (construirApp con `plugin`)
│   └── vendor/iswc-base/       ← tools del kit (no editar)
├── view/
│   ├── demo/                   ← galería de componentes (manifest.json)
│   └── panel/                  ← vista propia (shell `iswdt-panel` + demo)
├── docs/                       ← documentación: README.md (índice) + index.html (visor) + 010-General/
├── agents/                     ← material de los agentes: specs/ · runbooks/ · scripts/
├── scripts/{build,gate,vendor}/
├── tests/<area>/*.test.ts      ← pruebas (formato común del kit)
├── specs/                      ← FOUNDATION, W2H, especificar-what, foundation/, iswc/
└── dist/cdn/                   ← artefactos del build (se versionan: es lo que se sirve)
```

<!-- INICIO-INDEX-DOCS -->

## Documentos (índice)

> Los `.md` de la espina documental del repo (raíz, `docs/`, `agents/`, `specs/`, `runbooks/`),
> con lo que sirve cada uno. Los huérfanos los comprueba el verificador de estructura.

### Raíz

| Documento | Para qué sirve |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Contrato completo en [`AGENTS.md`](AGENTS.md). Estándar común de las LIBs ISWC: [iswc-foundation](https://github.com/Jeff-Aporta/is-webcomponents/blob/40b8c21e95cf6e98055422b810c39817286df051/skill… |
| [README.md](README.md) | Librería (plugin) de Web Components sobre el kit **iswc-base**, creada con `create-iswc-lib` (estándar **iswc-foundation**): misma estructura, mismas tareas y mismas reglas que las apps iswc. |

### `docs/` (documentación)

| Documento | Para qué sirve |
|---|---|
| [docs/README.md](docs/README.md) | Librería (plugin) de Web Components sobre el kit **iswc-base**, creada con `create-iswc-lib` (estándar **iswc-foundation**): misma estructura, mismas tareas y mismas reglas que las apps iswc. |
| [docs/010-General/010-Que-es.md](docs/010-General/010-Que-es.md) | Librería (plugin) de Web Components sobre el kit **iswc-base**, creada con `create-iswc-lib` (estándar **iswc-foundation**): misma estructura, mismas tareas y mismas reglas que las apps iswc. |

### `agents/` (material de los agentes)

| Documento | Para qué sirve |
|---|---|
| [agents/runbooks/README.md](agents/runbooks/README.md) | Los **runbooks** describen el CÓMO: los encargos repetibles ya resueltos, con pasos numerados, verificación por paso y qué hacer si falla. |
| [agents/scripts/README.md](agents/scripts/README.md) | Los **scripts** son las herramientas: escaneos, verificadores y pins. Con `--ayuda`, salida JSON y códigos 0/1/2. |
| [agents/specs/README.md](agents/specs/README.md) | Las **specs** describen el QUÉ: el comportamiento observable, los contratos y los criterios de aceptación. Sobreviven a los refactors. |

### `specs/` (specs WHAT)

| Documento | Para qué sirve |
|---|---|
| [specs/FOUNDATION.md](specs/FOUNDATION.md) | 1. **Fuente única**: `specs/foundation/*.md`. El estándar de cómo se escriben: [`especificar-what.md`](especificar-what.md). 2. **Prioridad**: `[W-*]` primero; `[HW-*]` como guía con libertad; `[HS… |
| [specs/README.md](specs/README.md) | **Normativo**: [`FOUNDATION.md`](FOUNDATION.md), [`W2H.md`](W2H.md) y [`foundation/`](foundation/README.md). Si algo en otra parte contradice a `foundation/`, gana `foundation/`. |
| [specs/W2H.md](specs/W2H.md) | Antes de cerrar cualquier cambio observable: lo que el usuario ve o puede hacer, un estado, un mensaje, un componente o vista nuevos (o su API pública: tag, atributos, props, eventos), una llamada… |
| [specs/especificar-what.md](specs/especificar-what.md) | Copia sembrada por `create-iswc-app` desde el kit (`iswc-base/skills/iswc-foundation`). Todas las apps ISWC especifican y prueban igual, para que cualquier agente, en cualquier sesión, siga lo mismo. |
| [specs/foundation/10-plataforma.md](specs/foundation/10-plataforma.md) | Datos ISWC es una aplicación estática (HTML + módulos ES servidos tal cual, sin framework) construida con el kit iswc-base (`iswc-*`) y componentes propios `iswdt-*`. |
| [specs/foundation/20-componentes-y-vistas.md](specs/foundation/20-componentes-y-vistas.md) | La app es una única página hecha de piezas con nombre propio (`<iswdt-…>`) sobre el kit iswc-base. Cada pieza muestra una parte concreta, recibe datos (atributos o `props`) y avisa hacia arriba con… |
| [specs/foundation/30-galeria-y-estilos.md](specs/foundation/30-galeria-y-estilos.md) | La galería de una LIB (plugin) es su demo: una ficha por componente (`iswc-preview/v1`), el catálogo en la barra lateral y el estado en la URL (`?s=`). La LIB no reimplementa la galería: usa la del… |
| [specs/foundation/70-pruebas-gate-y-sync.md](specs/foundation/70-pruebas-gate-y-sync.md) | Ningún cambio llega al entregable sin la batería COMPLETA en verde. Las pruebas son la especificación ejecutable: si `src/` y `view/` se reconstruyen, el catálogo de la sección 6 dice qué debe segu… |
| [specs/foundation/80-vista-panel.md](specs/foundation/80-vista-panel.md) | La LIB `iswc-datos` publica componentes de datos sueltos (indicadores, tabla, kanban, hoja de cálculo, transferencia, traza…). La vista `panel` es la página donde se ven **juntos**: un panel que mu… |
| [specs/foundation/README.md](specs/foundation/README.md) | Desde estas specs se reconstruye la app ([`../FOUNDATION.md`](../FOUNDATION.md)); se mantienen con [`../W2H.md`](../W2H.md). Prioridad: WHAT > HOW WEAK > HOW STRONG. Reglas de redacción: [`_BRIEF.m… |
| [specs/foundation/_BRIEF.md](specs/foundation/_BRIEF.md) | Objetivo: specs AUTOSUFICIENTES. Si `src/` y `view/` se borran, agentes HOW «ciegos» deben poder reconstruir la app SOLO con estas specs (con patrones nuevos si quieren), cumpliendo todo lo exigido… |
| [specs/iswc/README.md](specs/iswc/README.md) | Copias sembradas por `create-iswc-app` desde el kit (`iswc-base/skills/iswc-foundation`). Son el estándar común de TODAS las apps ISWC: si una regla cambia, cambia en el kit y se vuelve a sembrar. |
| [specs/iswc/actualizar-pin.md](specs/iswc/actualizar-pin.md) | Los pines son **fijos**: un único SHA de 40 hex ya publicado, igual en todo HTML/TS. Nunca `@main`, `@latest`, SHA corto, GitHub Pages ni ramas en raw. El kit no escribe en la app: la app se actual… |
| [specs/iswc/demo-componente.md](specs/iswc/demo-componente.md) | La galería (`view/demo/index.html`) es la **compartida del kit** (el shell `<iswc-doc-demo>` + la galería del kit): la app no pinta nav, ni layout, ni playground. Solo aporta su catálogo (`view/dem… |
| [specs/iswc/nueva-vista.md](specs/iswc/nueva-vista.md) | Referencia viva: `view/hola/`. Cada vista es un mini-proyecto autocontenido. |
| [specs/iswc/nuevo-componente.md](specs/iswc/nuevo-componente.md) | Referencia viva: `<iswdt-hola>` (`view/hola/components/`). Copia su forma. |
| [specs/iswc/kit/PROMPT.md](specs/iswc/kit/PROMPT.md) | title: ISWC (Instrucciones para LLM) tags: [iswc-base, skills] aliases: [PROMPT, prompt] |
| [specs/iswc/kit/SKILL.md](specs/iswc/kit/SKILL.md) | name: iswc-base description: >- Obliga a reusar el kit iswc-* (Jeff-Aporta/is-webcomponents) al fundar o extender apps de web components sin framework. Usar cuando hay CDN loader.min.mjs / is-base… |
| [specs/iswc/kit/catalog.md](specs/iswc/kit/catalog.md) | title: Catálogo iswc- (inventario completo) tags: [iswc-base, skills] aliases: [catalog] |
| [specs/iswc/kit/reference.md](specs/iswc/kit/reference.md) | title: Intención → componente is- tags: [iswc-base, skills] aliases: [reference] |
| [specs/iswc/kit/tools/build.md](specs/iswc/kit/tools/build.md) | title: /iswc-base:build tags: [iswc-base, skills] aliases: [build] |
| [specs/iswc/kit/tools/local.md](specs/iswc/kit/tools/local.md) | title: /iswc-base:local tags: [iswc-base, skills] aliases: [local] |
| [specs/iswc/kit/tools/migrate.md](specs/iswc/kit/tools/migrate.md) | title: /iswc-base:migrate tags: [iswc-base, skills] aliases: [migrate] |
| [specs/iswc/kit/tools/runtime.md](specs/iswc/kit/tools/runtime.md) | title: /iswc-base:runtime — APIs sin custom element tags: [iswc-base, skills] aliases: [runtime] |

<!-- FIN-INDEX-DOCS -->
