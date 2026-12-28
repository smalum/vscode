# Changelog

## Unreleased

## 0.2.65 — 2026-12-28

- Rebuilt against the shared parser, layout and renderer to match the current Smalum editor.
- Introduced the opt-in grid-based geometry profile for portable diagrams. Existing diagrams retain their original coordinate semantics; explicit positions, dimensions, ports and pinned routes remain authoritative.
- Unified automatic route and label geometry across rendering channels; improved orthogonal corridor placement, terminal turns and parallel edge handling.
- Improved measured text wrapping and caption placement, including long Unicode database, component and staff labels, activity and state containers, and class/model text.
- Refined BPMN gateway and lane geometry, C4 routing, infrastructure orthogonal defaults, use-case curves/layout, and contour-aligned UML database/cloud/queue glyphs.

## 0.2.64 — 2026-12-21

- Opaque referral invite and a single SVG scrub in Preview (BUG-3442 / BUG-3444).
- Preview stays current and handles a refused browser open (BUG-3572 / BUG-3571).
- Mirror manifest separated from the monorepo build (ENH-3573).
- Rebuild against current `@smalum/core` + `@smalum/render` (changes since 2026-12-04):
  - Class/ER/sequence header band in host SVG matches the canvas; textFit ignores the class-head AABB (BUG-3386).
  - Structural SVG scrub of the rendered output (ENH-3569 / BUG-3568).
  - Mandatory WARNING on the second line of the `SM:` overlay on reconcile (BUG-3559); islands lint for Mermaid C4, flowchart, struct and IDEF1X/IDEF3 (BUG-3558 / BUG-3560 / BUG-3561 / BUG-3562).
  - Struct auto-layout uses a tree for rooted forests (BUG-3189).
  - Keep alignment spaces in native flow labels; leading spaces after target/«:» do not wrap the label (BUG-3505).
  - Do not let MCP write a soft-pin seat into the `SM:` overlay (BUG-3406).
  - Double-click on a link edits only the clicked edge (BUG-3498).
  - C4: straighten links along an available axis (BUG-3590), more readable fresh flat/nested/star layouts with label room (ENH-3591), faster dense open — A* grid stamped by AABB, first hop split by frames (BUG-3672).
  - Orthogonal routes: keep a clean auto-route on small moves (ENH-3588), repair cut automatic routes locally, distinguish pinned seats from automatic locks (ENH-3589).
  - DFD: keep a straight link when rounding the overlay (BUG-3606); edit the selected flow and keep the canvas label current (BUG-3629).
  - Mermaid subgraph captions stay inside their frames; C4 boundary captions unchanged (BUG-3607).
  - Activity `while` guard evaluated on every iteration (BUG-3713).
  - BPMN: reject XOR branches with a single task target (BUG-3760).

## 0.2.63 — 2026-12-04

- Rebuild Preview against current `@smalum/core` + `@smalum/render` (parity with SPA / host SVG):
  - BPMN store ports on Camunda contour, not AABB (BUG-3121).
  - BPMN chronology: handshake columns, shared sink, catch/end deconflict (ENH-3129).
  - Compact default PlantUML state lifecycle layout (BUG-3163).
  - Wrap long activity decision labels in host SVG (BUG-3165).
  - Wrap BPMN annotation text to shape width in host SVG (BUG-3173).
  - Ignore overlay `w`/`h` for fixed-size glyphs on load (BUG-3176).
  - BPMN label quotes / second-pass message parse (BUG-3181 / BUG-2972 / BUG-2970).

## 0.2.62 — 2026-12-01

- Cap Preview SVG cache with an LRU (64 entries) and clear it on deactivate so long editing sessions do not retain unbounded SVGs in the extension host (BUG-3016).
- Pin `@vscode/vsce` and `ovsx` in `devDependencies` and package via local `vsce` (BUG-2994).

## 0.2.61 — 2026-11-26

- New extension icon: brand tile with the «hare» mark (SM-2900 / ENH-2899).
- Keep one «Move blocks on canvas →» CTA: built-in Markdown Preview uses a direct `https:` link because it blocks extension `command:` links; standalone Preview still resolves `smalum.zone` through the extension command. The static alternate-zone link stays removed.
- Rebuild Preview against current `@smalum/core` + `@smalum/render`:
  - BPMN input synonym `nonstop` for start events (ENH-2873).
  - BPMN gateway sugar: `if` declarations (ENH-2877).
  - BPMN context editing and canvas modes; sequence-flow links preserved on edit (ENH-2882 / BUG-2885).
  - BPMN structural canvas patcher over the full dialect (ENH-2890).
  - Preserve current canvas geometry, edge routes and labels in SPA, catalog and MCP PNG exports (BUG-2894).
  - BPMN single lane dividers, event/gateway edge contacts, four N/E/S/W ports, and multiline synchronized pool/lane title bands (BUG-2916 / BUG-2917 / BUG-2918 / BUG-2920).

## 0.2.60 — 2026-11-24

- Rebuild Preview against current `@smalum/render`: folded-document Note (ENH-2863); Mermaid component group layout and captions (BUG-2858 / BUG-2859); BPMN event labels stay inside pools and lanes (ENH-2813).
- C4 ports and label regressions (BUG-2848 / BUG-2849 / BUG-2850), Infra cloud outline in dark theme (BUG-2856), consistent SM overlay coordinates and captions (BUG-2864).

## 0.2.59 — 2026-11-22

- Rebuild Preview against current `@smalum/render`: тёмная тема красит куб UML deployment node (BUG-2512); новый знак Sm+булавка в ассетах (ENH-2632).

## 0.2.58 — 2026-11-19

- Preview CTA is only «Move blocks on canvas →» / «Расставить блоки мышью →» — drop the secondary «Open on smalum.ru / .io» zone link (ENH-2630). Zone still comes from `smalum.zone` + health on open.

## 0.2.57 — 2026-11-19

- Show a parser-diagnostics counter in Markdown and standalone Preview headers; expand it for severity, line, short message and a Smalum documentation link (ENH-2591 / ENH-2592).

## 0.2.56 — 2026-11-11

- PlantUML activity action corner radius matches SPA `.action` (`rx=18`); Mermaid flowchart `[…]` stays sharp (`rx=2`, BUG-418). Rebuild Preview against `@smalum/render` (BUG-2409).

## 0.2.55 — 2026-11-09

- Sequence `alt`/`loop` fragment frames are outline-only so lifelines stay visible under the box (BUG-2377); rebuild Preview against current `@smalum/render`.


## 0.2.54 — 2026-11-09

- Setting `smalum.zone` (`auto` / `ru` / `io`): open the matching `app.smalum.*` host; `auto` picks by IDE language and falls back after a short health check when the preferred zone is blocked (ENH-2371).
- CTA keeps a small «Open on smalum.ru / .io» link to the other zone (IDE vs browser proxy).
- UTM: `utm_term=zone-ru|zone-io` for Matomo.
- Rebuild Preview against current `@smalum/core` / `@smalum/render` edge routing (orthogonal corridor, bezier ends/normals, class height snap, pinned-via heal) so Scene matches SPA silent Apply / Ctrl+C full-diagram PNG (ENH-2374). No second edgePath in the host.
- Changelog hygiene: `SM: edges … jump|nojump` was legacy wording (SM-1428); hops are ignored — only `step|sharp|straight|bezier` + `via` matter.

## 0.2.53 — 2026-11-06

- Remove **Smalum: Копировать SVG** and **Smalum: Экспорт SVG…**. Saving an SVG file stays in `smalum-cli` and MCP `export_svg` (ENH-2291). Preview is unchanged.

## 0.2.52 — 2026-11-01

- README and Marketplace / Open VSX description: note that the Smalum interface is Russian-only for now, English version planned (ENH-2153).

## 0.2.51

- Core: heal nested package overlay seats on apply (BUG-2121 class); activity/BPMN stack reorder seat sync (BUG-2120).
- Includes 0.2.50: drop «Копировать исходник» under preview (BUG-2116).

## 0.2.50 — 2026-10-31

- Rebuild Preview so the dropped «Копировать исходник» CTA is gone from the shipped VSIX (only «Move blocks on canvas →» / «Расставить блоки мышью →» under the diagram). Build asserts the clear bundle has no `smalum-cta-copy` before obfuscation (BUG-2116 / ENH-2072).

## 0.2.49 — 2026-10-29

- Marketplace / Open VSX README: drop the internal Manual QA corpus (`fixtures/kladovshchik/`) section from the public listing (EN + RU).

## 0.2.47 — 2026-10-29

- Remove the separate «Копировать исходник» / `smalum.copySource` CTA — open already copies the source and opens `?paste=1` (ENH-2072).

## 0.2.46 — 2026-10-29

- CTA «Move blocks on canvas →» / «Расставить блоки мышью →»: copies the diagram source and opens the app with `?paste=1` plus UTM (`utm_source=plugin`, `utm_medium=vscode`) so Matomo can attribute the visit.
- Same paste + UTM path as the Obsidian adapter (guest editor stays on `/app` on combined hosts).

## 0.2.45 — 2026-10-29

- Preview SVG: scrub before webview mount (same inert policy as SPA export) — no active markup (`script` / `on*` / `javascript:`) reaches the preview DOM.
- Sequence (PlantUML / Mermaid): phase dividers, message-label wrap, participant order, self-loops / arrows, delay styling — same `@smalum/render` as silent Apply in the SPA.
- Edge labels: halo over connections (no opaque label box).
- Product cut: DMN and custom notation packs removed from preview (same slice as the editor).

## 0.2.44 — 2026-10-21

- Mermaid: unsupported dialects (`erDiagram` / `gantt` / …) — explicit warning, not flowchart fallback; flowchart chaining / `&` fan-out; sequence `autonumber` / `par`/`and`; state concurrency / fork.
- PlantUML sequence: `create` / `destroy`, visual `autonumber`, keyword `return`, `ref over`, separator `==` (same meaning as silent Apply in the SPA).

## 0.2.43 — 2026-10-19

- `docker-compose.yml` / `.yaml`: Preview рисует **UML deployment** (artifact / database / node), не C4 Container (SM-1778). Тот же `@smalum/render`, что SPA и smalum-cli.

## 0.2.42 — 2026-10-19

- `docker-compose.yml` / `.yaml`: Preview и Copy/Export SVG рисуют C4 Container из YAML (тот же `@smalum/render`, что SPA и smalum-cli). Activation на `yaml` / `dockercompose` (SM-1765 / SM-1766).

## 0.2.41 — 2026-10-15

- Marketplace listing README is English; Russian text lives in `README.ru.md` (ENH-1637).

## 0.2.40 — 2026-10-14

- IDEF0 / IDEF1X / IDEF3: превью `.sm` и fence `sm` рисует тот же SVG, что silent Apply в SPA и smalum-cli (`//smalum/idef0|idef1x|idef3[/pfdd|ostn]`).

## 0.2.39

- Наконечники связей: геометрия из `@smalum/render` (ENH-1394) — тот же силуэт, что в SPA.

## 0.2.38 — 2026-10-10

- C4: `BiRel` / `Rel_Back` — наконечники на обоих концах связи, как на холсте (BUG-1388).
- Предупреждение про острова блоков для DFD, C4 и Infra (зоны, рамки и сети в счёт не входят) (BUG-1385, SM-1390).
- Infra `saas` / `cloud` / `paas`: рамка по пропорции глифа, без letterbox (BUG-1378).
- Тесная запись ребра `A-B` читается так же, как `A - B` (BUG-1375).
- Mermaid: короткий `if` — ромб, не шестиугольник activity (BUG-1377).

## 0.2.37 — 2026-10-07

- BPMN: Camunda-глифы (круги start/end, ромбы XOR) снова инлайнятся в бандл на Windows — превью совпадает с холстом (BUG-1306).

## 0.2.36 — 2026-10-05

- «Открыть в Smalum»: после копирования исходника открывается `app.smalum.io/?paste=1`, приложение читает буфер и показывает ту же схему (BUG-1251).
- Канон хостов: ссылки и CTA ведут на `*.smalum.io` (cutover с `.ru`).
- SVG-превью: метаданные provenance в экспорте (SM-990); остаточные наложения подписей infra убраны (ENH-1265) — тот же смысл, что silent Apply в SPA.

## 0.2.35 — 2026-10-02

- Infra: каталог Cisco Network Topology Icons, tight-crop и порты по внешнему контуру глифа — тот же SVG, что в редакторе (SM-1101, BUG-1106, BUG-1109).
- Связи infra: `--` пунктир, `->` сплошная стрелка, `-->` пунктирная стрелка; шина ethernet-bar (BUG-1108).
- Use case: человечек и эллипс в SVG-превью (BUG-1103).
- Оверлей `SM: unit grid` и `origin parent` читаются так же, как на холсте (SM-986, SM-987).

## 0.2.34 — 2026-09-29

- Infra: превью рисует многострочные подписи `<tspan>` и тот же SVG, что `smalum-cli` 1.1.3 (BUG-1070, BUG-1067).

## 0.2.33 — 2026-09-29

- Infra: превью `.sm` и fence `sm` рисует весь каталог символов (кроме `unknown`) тем же SVG, что `smalum-cli` 1.1.2 (SM-1088).
- Сахар подписи связи (ENH-1066): `id1-id2: text` принимается так же, как канон `id1-id2 text`.

## 0.2.32 — 2026-09-26

- Портативный оверлей BUG-1037: превью читает документную строку `SM: edges step|straight|bezier` (legacy `jump|nojump` ignored, SM-1428) и `via` на рёбрах — тот же тип линии и изгибы, что в редакторе после копирования исходника.
- Панель кода в приложении снова скрывает хвост `SM:` (BUG-1036); в файл и в превью оверлей по-прежнему входит.

## 0.2.31 — 2026-09-26

- Подписи рёбер в превью измеряются по вшитым метрикам шрифта (как в smalum-cli, SM-981): посадка подписей и ширина SVG совпадают с `smalum-cli` байт-в-байт и не зависят от шрифтов ОС.
- Единое решение о повороте подписи на короткой вертикали (BUG-860, ADR-55): одно правило во всех каналах — превью VS Code, smalum-cli, GitLab, Obsidian и SVG-экспорт веба.
- Неизвестный заголовок `//smalum/<тип>` определяется общим детектором (BUG-1008); превью рисует как раньше (PlantUML).
- SVG вне браузера больше не чёрный (BUG-1010): в атрибутах `fill`/`stroke` — обычные цвета светлой темы вместо `var(--smalum-…)`. Превью по-прежнему следует теме VS Code (слой `style` поверх цветов). Новые команды **Smalum: Копировать SVG** и **Smalum: Экспорт SVG…** — тот же SVG, что у `smalum-cli`.
- Ссылки пакета (homepage, bugs, README) ведут на smalum.ru; внутренних адресов в пакете нет.

## 0.2.30 — 2026-09-25

- DFD: группы блоков `ИмяГруппы { … }` (SM-982). Рамка — как у C4 System_Boundary, но сплошная линия и прямые углы; подпись — имя группы. Вложенные группы, пустая группа `Имя { }`, имена с пробелами (другие знаки — в кавычках).
- Превью рисует рамку под потоками, как холст smalum.ru; позиция и размер рамки берутся из оверлея `// SM: node "group:<имя>" …`.
- Старые DFD без групп рисуются без изменений.
- Роль LLM (системный аналитик) — версия 1.1.0 (SM-983): синтаксис групп DFD, версия роли в шапке.
- C4: подписи и рамки границ (BUG-993/994).
- Маршруты потоков вокруг групп DFD и запись расстановки в `SM:` при правке холста — `commitCanvasLayout` (BUG-1002/1003).
- F5 восстанавливает текст редактора вместе с `SM:` — расстановка не теряется (BUG-1003).

## 0.2.29

- Class: «interface» и заметки к классам (BUG-967).
