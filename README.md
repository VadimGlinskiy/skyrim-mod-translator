# Skyrim Mod Translator

Скрипт `eet_tool.py` и скилл `SKILL.md`, чтобы переводить моды на TES V: Skyrim (LE / SE / AE) на русский по канону официальной локализации. Работает с XML из ESP-ESM Translator (EET4). Нужен только Python 3.10+.

Репозиторий только для Skyrim. Для других игр серии есть отдельные репозитории.

## Что лежит в репозитории

- `eet_tool.py` - инструмент на стандартной библиотеке Python.
- `SKILL.md` - правила перевода, проверки тегов и порядок работы агента.
- `data/BDD_SkyrimSE_EN-RU.xml.gz` - база перевода Skyrim SE: 83 261 запись, 7,5 МБ.

`data/bdd.sqlite` (около 66 МБ) и `data/tm.sqlite` не коммитятся: они собираются локально.

## Как работает

1. **База в репозитории.** `data/BDD_SkyrimSE_EN-RU.xml.gz` при первом запуске превращается в `data/bdd.sqlite`. В базе 44 группы и 66 пар `GRUP.CHAMP`, в том числе `INFO.NAM1`, `INFO.RNAM`, `DIAL.FULL`, `QUST.NNAM`, `ARMO.FULL`, `WEAP.FULL`, `BOOK.DESC`, `MESG.DESC`, `SHOU.DESC`, `WOOP.TNAM`, `PERK.DESC` и другие поля из `DEFGRUPS.txt`.
2. **Подготовка.** `prepare` чистит XML, подставляет известные строки из BDD и `tm.sqlite`, убирает дубли книг и одинаковых реплик, режет мод на компактные куски и складывает проблемные статусы в `status_issues.json`.
3. **Короткие глоссарии.** `slice-all` дает каждому куску только те термины, которые в нем реально встречаются.
4. **Проверка и запись.** `audit` проверяет пропуски, запрещенные символы, `cp1251`, пробелы перед знаками, сохранность тегов и форматов, «вы» и род игрока. `apply` пишет перевод в XML, сохраняя BOM и CRLF, и ставит `STATUS=50` («На проверке»).

## Теги и форматы

Для Skyrim проверяются 1-в-1:

- `<Alias=...>`, `<Alias.Pronoun=...>`, `<Alias.PronounCap=...>`, `<Alias.PronounObj=...>`, `<Alias.PronounPos=...>`, `<Alias.PronounPosObj=...>`;
- `<Global=...>`, `<Token=...>`, `<mag>`, `<dur>`, `<area>`;
- `[pagebreak]` и HTML-теги книг;
- `%s`, `%d`, `%.0f` и другие подстановки.

Если тег потерян или изменен, `audit` показывает `tag_err`, а `apply` не записывает файл.

## Символы

Проверено по `bdd.sqlite`:

- есть и разрешены: `«`, `»`, `”`;
- нет и по умолчанию запрещены: `ё`, `Ё`, `—`, `–`, `…`.

Пиши обычным `cp1251`-текстом: `"`, `-`, `...`. Если ванильный термин из BDD уже содержит типографский символ, сохраняй его написание.

## Как пользоваться

```powershell
cd D:\Projects\skyrim-mod-translator

# найти канон
python eet_tool.py lookup "Whiterun" "Alduin" "Dragonborn"

# подготовить мод
python eet_tool.py prepare "D:\Projects\ESP\MySkyrimMod.xml" --work "work\MySkyrimMod"

# после перевода сущностей
python eet_tool.py build-glossary --work "work\MySkyrimMod"
python eet_tool.py slice-all --work "work\MySkyrimMod"

# проверить и записать
python eet_tool.py apply "D:\Projects\ESP\MySkyrimMod.xml" --work "work\MySkyrimMod"
```

Скилл подключается копированием `SKILL.md` в `C:\Users\<имя>\.agents\skills\skyrim-mod-translate\SKILL.md`. Если репозиторий лежит не в `D:\Projects\skyrim-mod-translator`, поправь путь внутри скилла.

Готовый `.xml` заливается обратно в ESP-ESM Translator. Строки будут со статусом `50`, их можно проверить и собрать `.esp`.

## Команды вручную

```powershell
python eet_tool.py lookup "Whiterun" "Alduin" "Dragonborn"
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py tm-import "D:\Projects\ESP\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy  # выгрузить старые диалоги с "вы" (или --mode ty) в chunks\pronouns.txt
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

## BDD

`index-bdd` понимает `.xml`, `.xml.gz` и бинарный `.eet` (EET4). Репозиторий собран на Skyrim SE. Для LE можно пересобрать базу из `BDD_Skyrim_EN-RU.eet`:

```powershell
python eet_tool.py index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Skyrim_EN-RU.eet" --dump-xml "data\BDD_Skyrim_EN-RU.xml.gz"
```

## Тест на реальном моде

A/B-тест в двух отдельных пустых сессиях на **`Gearfall_3CAAF0A2.xml`** (2 626 записей). Одна и та же модель (`opencode/subq-savant-1.4-free`), цифры из `opencode.db`:

| Что мерили | Без скилла (A) | Со скиллом и `eet_tool.py` (B) | Разница |
|---|---:|---:|---:|
| Время | ~30 мин | **25 мин 02 с** | **-17%** |
| Макс. контекст | 313 742 | **152 118** (воркеры 116 656) | **-51,5%** |
| Всего токенов* | 7 791 095 | 11 094 771 | +42,4% |
| Cache read* | 7 207 552 | 9 724 032 | +34,9% |
| Output + Reasoning* | 207 939 | 427 579 | +105,6% |
| Старые `STATUS=98/52` | **снесены** (`2626×50`) | **сохранены** (`2573×50, 0×99`) | — |
| Ошибки пола ГГ / глифы (`ё`) | пролезли (`нашёл`/`отдал`, `ждёт`) | **0** реальных / **0** глифов | — |

*\*Плюс по токенам в B дали накладные расходы LLM-оркестратора (`76` вызовов на раздачу чанков и проверку результатов), повторный проход правок после `audit` (`13` форм рода ГГ + `2` «вы» -> «ты») и более глубокий reasoning воркеров.*

- **Экономия `prepare`:** `Auto-1C` — 34 записи, дубли — 5, `STATUS=80` — 19. Нарезка `*_glossary.md` дала `50 805` Б против `166 138` Б полного глоссария (**-69%**).
- **Качество и безопасность:** в B пойманы и исправлены `13` реальных форм рода ГГ и `2` обращения «вы» -> «ты», все `0` критических ошибок `audit` (`BOM`, `CRLF`, `0` одиночных LF, `0` расхождений тегов/плейсхолдеров).
- Перевод крупных модов (`> 1 000` записей) изолированными воркерами почти вдвое ускорил B относительно односессионного запуска (`51:08 -> 25:02`) и срезал `Cache read` с `21,21M` до `9,72M`.

## Другие игры

- [TES III: Morrowind](https://github.com/VadimGlinskiy/morrowind-mod-translator)
- [TES IV: Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator)
- **TES V: Skyrim** (этот репозиторий)
- [Fallout 3](https://github.com/VadimGlinskiy/follaut3-mod-translator)
- [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator)
- [Fallout 4](https://github.com/VadimGlinskiy/fallout4-mod-translator)

## Лицензия

[Apache 2.0](LICENSE)
