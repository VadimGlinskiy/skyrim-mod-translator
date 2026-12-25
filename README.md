# Skyrim Mod Translator

![Format](https://img.shields.io/badge/format-EET4%20XML-2f81f7?style=flat)
![Python](https://img.shields.io/badge/python-3.10%2B-3776ab?style=flat&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-2ea043?style=flat)
![Canon](https://img.shields.io/badge/canon-Official%20RU%20(UTF--8)-d29922?style=flat)
![License](https://img.shields.io/badge/license-Apache%202.0-lightgrey?style=flat)

Скрипт (`eet_tool.py`) и скилл для нейросетей (`SKILL.md`) для перевода модов **TES V: Skyrim (LE / SE / AE)** на русский по канону официальной локализации. Работает с XML из ESP-ESM Translator (EET4), требует только Python 3.10+ без сторонних библиотек.

> [!TIP]
> **Выборочный перевод (`--only`).** Мод можно переводить не целиком, а по отдельным категориям (указываются в `prepare` через запятую, например `--only entity,quest`):
> - `entity` — названия предметов, оружия, брони, заклинаний, перков, локаций, фракций и имена NPC;
> - `script` — скриптовые сообщения и всплывающие окна;
> - `quest` — записи журнала и цели квестов;
> - `book` — тексты книг и записок;
> - `dialogue` — темы и реплики диалогов.

## Зачем это нужно

Если просто отдать нейросети XML мода, она тратит лишние токены и ломает файл:
- заново перечитывает базу перевода на мегабайты и тащит весь глоссарий в каждом запросе;
- переводит одинаковые книги и реплики по нескольку раз;
- ломает теги `<Alias=...>`, `<Global=...>`, `<mag>`/`<dur>`, `[pagebreak]` и ставит `ё`, `—`, `…`, которых нет в базе SE;
- затирает старые статусы мода или пропускает строки со `STATUS=80`.

`eet_tool.py` берёт всю механику на себя — нейросеть занимается только переводом.

## Как это работает

1. **Выгрузка.** Открываешь `.esp`/`.esm` в ESP-ESM Translator и экспортируешь в `.xml`.
2. **Подготовка (`prepare`).** Скрипт сохраняет бэкап, отсекает код и мусор, сам подставляет ванильные строки из официальной базы (и прошлых переводов из `tm.sqlite`), убирает дубли и режет остаток на пачки.
3. **Словарь мода.** Сначала переводятся имена, места и предметы — из них собирается единый глоссарий, чтобы названия не прыгали по всему моду.
4. **Перевод с полным контекстом.** Скрипт выдаёт компактные пачки с короткими вырезками словаря, упаковывает мелкие диалоги целыми сценами (`--pack-scenes`), передаёт агенту **кто говорит (имя, пол, раса), тему, квест, прошлые реплики сцены и подсказку из `SCTX`-скрипта**, после журнала квестов собирает **пересказ сюжета (`PLOT_SUMMARY.md`)**, а для похожих ванильных книг находит **эталон из официальной базы (`1c_refs`)**. Теги (`<Alias=...>`, `<Global=...>`, `<mag>`, HTML книг) и `%s`/`%d` прячутся за маркеры, следующая задача выдаётся сразу при сдаче текущей (`submit-task --next --inline auto`), а запрещённые `ё`, `—`, `–`, `…` и пробелы перед `!`/`?` вне тегов чинятся автоматически (`«»` и UTF-8 сохраняются). Если сессия оборвётся — работа продолжится с того же места.
5. **Проверка (`audit`).** Проверяет маркеры, теги, `[pagebreak]`, битую кодировку (`??????`), запрещённые символы базы SE, статус `80`, лишнее «вы» и пол игрока.
6. **Безопасная сборка (`apply`).** Подменяет английские буквицы книг (`Illuminated_Letters`) на русские (или убирает латинскую картинку, если русской нет), перепроверяет XML, BOM и CRLF и пишет результат со статусом `50` («На проверке», никогда не `99`). С `--output` исходник вообще не трогается.

**Что создаётся на диске:** под каждый мод заводится своя рабочая папка `work\<ИмяМода>\` — внутри лежат `orig_backup.xml` (резервная копия), `state\` (очередь SQLite и файлы ответов), `out\` (готовые пачки), `GLOSSARY.md` и `PLOT_SUMMARY.md`. Итоговый переведённый файл сохраняется туда, куда укажешь в `--output` (например, `MyMod_ru.xml` рядом с исходником).

## Быстрый старт

### 1. Скачать

```powershell
git clone https://github.com/VadimGlinskiy/skyrim-mod-translator.git D:\Projects\skyrim-mod-translator
```

База Skyrim SE (`data/BDD_SkyrimSE_EN-RU.xml.gz`, 83 261 запись) уже лежит в репозитории и сама проиндексируется при первом запуске. Если нужен Skyrim LE или другая база (`.xml`, `.xml.gz` или `.eet`):

```powershell
python D:\Projects\skyrim-mod-translator\eet_tool.py index-bdd --bdd "ПУТЬ_К_BDD.eet" --dump-xml "data\BDD_Skyrim_EN-RU.xml.gz"
```

### 2. Подключить скилл

Скопируй [SKILL.md](SKILL.md) в папку скиллов твоего агента (OpenCode, Claude Code, Antigravity и т. п.):

```text
C:\Users\ТВОЕ_ИМЯ\.agents\skills\skyrim-mod-translate\SKILL.md
```

Если репозиторий лежит в другой папке, поправь путь внутри `SKILL.md`.

### 3. Перевести мод

**Вариант А — через агента (по умолчанию).** Напиши агенту:

```text
Переведи мод для Skyrim по скиллу skyrim-mod-translate:
Файл: D:\Projects\ESP\MyMod.xml
Описание мода: [описание с Nexus или путь к README]
```

**Вариант Б — через локальную модель (LM Studio / `llama-server`).** Запусти сервер на `http://127.0.0.1:1234/v1` и выполни:

```powershell
python eet_tool.py translate "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --mode local --config "config.example.json" --output "D:\Projects\ESP\MyMod_ru.xml"
```

Скрипт подстраивает размер пачек под контекст модели (работает от **4096 токенов**), сам дробит длинные книги и умеет продолжать после обрыва (`--resume`).

Готовый `.xml` импортируй обратно в ESP-ESM Translator — все переведённые строки будут со статусом `50` («На проверке»).

## Основные команды

```powershell
# Подготовить мод целиком (бэкап, автоподстановка ванили, дедупликация, нарезка)
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"

# Подготовить только выбранные категории (entity, script, quest, book, dialogue)
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --only entity
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --only entity,quest

# Найти термин в официальной базе Skyrim
python eet_tool.py lookup "Whiterun" "Alduin" "Dragonborn"

# Проверить перевод и сохранить отчёт аудита
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --report "work\MyMod\audit_report.json"

# Собрать перевод в новый XML (исходник не меняется)
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --output "D:\Projects\ESP\MyMod_ru.xml"
```

<details>
<summary>Дополнительные команды, режимы, переменные среды и коды выхода</summary>

```powershell
# Оценить объём и прогноз токенов до запуска (без сети и создания work)
python eet_tool.py estimate "D:\Projects\ESP\MyMod.xml" --config config.example.json --report "estimate.json"

# Продолжить локальный перевод после обрыва
python eet_tool.py translate "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --mode local --config config.example.json --resume --output "D:\Projects\ESP\MyMod_ru.xml"

# Очередь задач для агента (упаковка целых сцен + выдача следующей пачки при сдаче)
python eet_tool.py next-task --work "work\MyMod" --pack-scenes --inline auto
python eet_tool.py submit-task --work "work\MyMod" --task-id "<ID>" --response "work\MyMod\state\answers\<ID>.json" --next --inline auto

# Прогресс, остаток и расходы
python eet_tool.py progress --work "work\MyMod"
python eet_tool.py progress --work "work\MyMod" --json
python eet_tool.py progress --work "work\MyMod" --chunk dial_01

# Ручная вычитка спорных строк
python eet_tool.py export-review --work "work\MyMod" --output "work\MyMod\reports\review_edit.jsonl"
python eet_tool.py import-review --work "work\MyMod" --input "work\MyMod\reports\review_edit.jsonl" --author "editor"

# Глоссарий, память переводов и точечная правка "вы/ты"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py tm-import "D:\Projects\ESP\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy

# Записать перевод прямо поверх исходного XML (старый вариант)
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

- **Облако и лимит бюджета:** `translate` поддерживает `--mode cloud` и `--mode hybrid` (книги в облако, остальное локально), если в [config.example.json](config.example.json) включён `allow_cloud: true`, ключ задан в переменной окружения, указаны тарифы и передан `--max-cost-usd`. Перед каждым запросом резервируется его верхняя цена.
- **Режим через переменную среды:**
  ```powershell
  $env:EET_TRANSLATOR_MODE = "local"     # переводить через LM Studio
  Remove-Item Env:EET_TRANSLATOR_MODE    # вернуть режим агента (по умолчанию)
  ```
  Явный `--mode` всегда главнее переменной.
- **Коды выхода:** `0` — готово; `2` — ошибка аргументов/конфига; `3` — перевод не завершён или есть строки на вычитку; `4` — сервер недоступен; `5` — упёрлись в бюджет; `6` — папка `work` от другого файла или занята.
- **Откат и автотесты:** с `--output` исходник и `orig_backup.xml` не меняются (достаточно удалить новый файл). Тесты без GPU и сети: `python -m unittest discover -s tests -v`.

</details>

## Замеры на реальном моде

A/B-тест в двух пустых сессиях на **`Gearfall_3CAAF0A2.xml`** (2 626 записей, модель `opencode/subq-savant-1.4-free`, данные из `opencode.db`):

| Показатель | Без скилла (A) | Со скиллом (B, 4 воркера) | Разница |
|---|---:|---:|---:|
| Всего токенов | 16 965 785 | **10 274 275** | **-39,4%** |
| Cache read | 16 133 504 | **8 973 056** | **-44,4%** |
| Макс. контекст | 369 902 | **181 249** (оркестратор 146 744) | **-51,0%** |
| Время | 51 мин 55 с | **~21 мин 25 с** | **-58,7%** |
| Закрыто `STATUS=80` | 0 (осталось 19) | **19** (`unreviewed_80 = 0`) | — |
| Переведено (`STATUS=50`) | 2 556 | **2 573** | +17 строк |

- **Экономия `prepare`:** `Auto-1C` — 34 записи, дубли — 5, `STATUS=80` — 19. Сумма `5` срезов `*_glossary.md` — `47 743` Б против `118 650` Б при передаче полного `GLOSSARY.md` в каждый чанк (**-59,8%**).
- **Результат:** `apply` прошёл чисто (`0` ошибок `audit`), старые `STATUS=98/52` сохранены (`49`/`2`), `STATUS=99` нет, BOM и CRLF на месте.

## Правила перевода

- Ваниль строго по официальной локализации из `bdd.sqlite` («Вайтран», «Довакин», «Алдуин», «Драконорожденный», «Братья Бури»).
- Вместо `ё`, `Ё`, `—`, `–`, `…` используются `е`, `Е`, `-`, `...` (по базе Skyrim SE; игра работает в UTF-8, кавычки `«»` разрешены).
- Теги `<Alias=...>`, `<Global=...>`, `<Token=...>`, `<mag>`, `<dur>`, `<area>`, `[pagebreak]`, HTML книг и `%s`/`%d`/`%.0f` сохраняются 1-в-1.
- В диалогах к игроку на «ты» («вы» — только ко множеству людей).
- Про игрока — без мужского и женского рода, нейтрально.

## Другие игры и проверка перевода

| Серия | Репозитории |
|---|---|
| **The Elder Scrolls** | [TES III: Morrowind](https://github.com/VadimGlinskiy/morrowind-mod-translator) · [TES IV: Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator) · **TES V: Skyrim** |
| **Fallout** | [Fallout 3](https://github.com/VadimGlinskiy/fallout3-mod-translator) · [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator) · [Fallout 4](https://github.com/VadimGlinskiy/fallout4-mod-translator) |
| **Проверка (QA)** | [Universal Mod Translation QA](https://github.com/VadimGlinskiy/mod-translation-qa) — независимая офлайн-проверка готовых XML (орфография, грамматика, смысл, теги, автопатчи) |

## Лицензия

[Apache 2.0](LICENSE)
