# README (ENG)

A single-file URL checker that runs in your browser. It never visits the links you scan.

**Features:** explainable risk score, URL anatomy, lookalike detection, compare and bulk modes,
local history with masking, Markdown/JSON/CSV export.

## Run
Open `index.html`, or publish it with GitHub Pages from the repository root.

## Test
Press "Run self-tests", or call `runDetectorTests()` in the console.

## Privacy
History and the allowlist stay in `localStorage`. Google Fonts is the only external resource.
Permalinks mask known secret parameters, but check a link before sharing it: paths and
other parameters can still identify you.

## Limits
Heuristics only, not a reputation feed or sandbox. The brand list and domain suffix list are
short and do not replace the Public Suffix List. A low score does not mean a link is safe.

Try it: https://kiberpopivas.github.io/phishing-detector/

---

# README (RU)

Однофайловый анализатор ссылок, который работает прямо в браузере. Он никогда не переходит по проверяемым ссылкам.

**Возможности:** объяснимая оценка риска, анатомия URL, поиск доменов-двойников, режимы сравнения и массовой проверки, локальная история с маскированием, экспорт в Markdown, JSON и CSV.

## Запуск
Открой `index.html` или опубликуй проект через GitHub Pages из корня репозитория.

## Тестирование
Нажми «Run self-tests» или вызови `runDetectorTests()` в консоли.

## Приватность
История и белый список хранятся в `localStorage`. Единственный внешний ресурс — Google Fonts. В постоянных ссылках известные секретные параметры маскируются, но перед отправкой всё равно проверяй ссылку: пути и другие параметры могут раскрыть лишнее.

Попробуй: https://kiberpopivas.github.io/phishing-detector/
## Ограничения
Только эвристики — это не фид репутации и не песочница. Список брендов и суффиксов доменов короткий и не заменяет Public Suffix List. Низкий балл не гарантирует безопасность ссылки.
