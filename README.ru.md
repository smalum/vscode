# Smalum

> English: [README.md](./README.md)

**Превью диаграмм как код** — BPMN, DFD, Struct, Infra, IDEF0 / IDEF1X / IDEF3, семейство PlantUML, Mermaid, SQL→ER — прямо в markdown.

## Боль

Схему пишут текстом: быстро, в git, рядом с кодом. Картинку автолейаут портит. Довели вид вручную — поправили строку исходника — раскладка сгорела.

Обычный визуальный редактор сохраняет вид, но убивает «схему как код»: файл перестаёт быть источником правды.

## Решение

Smalum: **текст = состав**, **мышь = вид**. Вид пишется обратно в тот же файл оверлеем `SM:` (координаты в комментариях). Следующий разбор берёт состав из кода, картинку — из оверлея.

Этот плагин — **read-only превью** того же разбора и того же оверлея, что в редакторе. Вставили блок исходника в `.md` — схема рисуется с вашей раскладкой. Любая поддерживаемая нотация из кода, не «одна картинка снаружи».

```plantuml
@startuml
' SM: x=120 y=80 w=160 h=60
participant "Клиент" as C
' SM: x=420 y=80 w=160 h=60
participant "Сервис" as S
C -> S: запрос
@enduml
```

Также: fence `sm` / `smalum` в Markdown, файлы `.sm` и PlantUML (`.puml` / `@startuml`). Команда **Smalum: Preview** — фигуры и оверлей как в [app.smalum.io](https://app.smalum.io). Файл SVG — `smalum-cli` и MCP `export_svg`, не команда плагина.

## Умеет / не умеет

| Умеет | Не умеет (намеренно) |
|-------|----------------------|
| Разбор BPMN, DFD, Struct, Infra, IDEF0 / IDEF1X / IDEF3, семейство PlantUML, Mermaid, SQL→ER | Редактирование холста мышью |
| Отрисовка с оверлеем `SM:` / `%% SM:` | Облако, шаринг, симулятор BPMN |
| Превью в markdown / `.sm` без сети к `*.smalum.io` | Запись оверлея из превью |

Полноценный холст, облако и гостевой редактор — на [app.smalum.io](https://app.smalum.io). Плагин и сайт говорят на одном языке и одном оверлее. Сам плагин холст мышью не правит. В облачном редакторе жесты нативного BPMN патчат тот же файл `.sm` (ADR-115, [ENH-2965](https://redmine.smalum.io/issues/2965)); для остальных нотаций состав задаётся только текстом ([ENH-2033](https://redmine.smalum.io/issues/2033)).

## Нотации

| Нотация | Вход |
|---------|------|
| BPMN | `//smalum/bpmn` |
| DFD | `//smalum/dfd` |
| Struct | `//smalum/struct`, `struct/staff` |
| Infra | `//smalum/infra`, `infra/flow`, `infra/l2`, `infra/l3` |
| IDEF0 / IDEF1X / IDEF3 | `//smalum/idef0`, `idef1x`, `idef3/pfdd`, `idef3/ostn` |
| PlantUML | `@startuml` |
| Mermaid | `flowchart`, `sequenceDiagram`, … + `%% SM:` |
| SQL→ER | `CREATE TABLE` |
| docker-compose → UML deployment | `docker-compose.yml` / `compose.yaml` (`services:` + `image`/`build`) |

## Установка

Публичные зеркала хранят готовые сборки, а не дерево исходников для сборки. Установите готовый релиз по инструкции ниже; сборка и упаковка выполняются в монорепозитории Smalum.

Из VS Code / Cursor Marketplace: **Smalum Preview** (`Smalum.smalum`).  
Cursor / VSCodium: Open VSX `smalum.smalum`.  
Или `.vsix` со страницы загрузок на [smalum.io](https://smalum.io).

## Ссылки

- Сайт: [smalum.io](https://smalum.io)
- Редактор: [app.smalum.io](https://app.smalum.io)
- Документация: [docs.smalum.io](https://docs.smalum.io)
- Файл роли для LLM: [docs.smalum.io/role.md](https://docs.smalum.io/role.md)

**Small language. Sharp diagrams.**

Обратите внимание: интерфейс веб-редактора Smalum на русском; английский — в планах.
