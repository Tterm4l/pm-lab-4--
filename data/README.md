# Данные проекта AirWatch Уфа

Версия 1.0 · Автор: Радмир Мухаметов

Здесь описано, где лежат данные, как их получить заново и что нельзя класть в репозиторий. Источники и лицензии: [sources.md](sources.md). Проверка качества: [../docs/data-quality.md](../docs/data-quality.md).

## Где что лежит

| Папка | Что внутри | В Git? |
|---|---|---|
| `data/raw/` | Выгрузки из источников (OSM, OpenAQ, Sensor.Community, Башгидромет) и `_download_log.json` | Нет, сырые данные хранятся на Google Диске, в папке `airwatch-ufa/data/raw` |
| `data/manual/` | Таблицы, которые заполняются вручную: население по районам, посты Башгидромета | Да, файлы маленькие |
| `data/processed/` | Очищенные слои: границы, районы, жилые зоны, станции (GeoPackage) и сводка `profile_summary.csv` | Да, если файл меньше 10 МБ |
| `data/validation.json` | Описание того, какие слои и поля ожидаются | Да |

## Как воспроизвести загрузку (15 минут)

1. Откройте на Google Диске папку `airwatch-ufa` (если её нет, ноутбук 01 создаст). Доступ нужен всем участникам.
2. Получите ключ OpenAQ: https://explore.openaq.org/register. В Colab слева значок ключа (Secrets), добавьте секрет `OPENAQ_API_KEY` и включите доступ ноутбуку. Ключ нельзя вставлять в ячейки и коммитить. Без ключа ноутбук пропустит OpenAQ и напишет об этом.
3. Откройте ноутбуки из папки `notebooks/` в Colab по порядку: `01_data_collection.ipynb`, `02_data_profiling.ipynb`, `03_spatial_analysis.ipynb`. Для каждого: Runtime, Run all.
4. Откройте `data/manual/bashgidromet_pnz.csv` и заполните столбцы lat и lon для четырёх постов по адресам (проверка на карте OpenStreetMap, формат 54.7xxx и 55.9xxx). Без координат пост в расчёт не попадёт.
5. Перед коммитом ноутбука очистите вывод ячеек: Edit, Clear all outputs.

Порядок и зависимости: 01 пишет в `raw`, 02 читает `raw` и пишет в `processed`, 03 читает `processed` и пишет карту и таблицы.

## Слои

| Слой | Файл | Источник | Объектов | Дата загрузки | Лицензия |
|---|---|---|---|---|---|
| Границы города | `processed/boundary.gpkg` | DS-01 OpenStreetMap | ЗАПОЛНИТЬ | ЗАПОЛНИТЬ | ODbL 1.0 |
| Районы | `processed/districts.gpkg` | DS-01 OpenStreetMap | ЗАПОЛНИТЬ (ожидаем 7) | ЗАПОЛНИТЬ | ODbL 1.0 |
| Жилые зоны | `processed/residential.gpkg` | DS-01 OpenStreetMap | ЗАПОЛНИТЬ | ЗАПОЛНИТЬ | ODbL 1.0 |
| Станции (единый слой) | `processed/stations.gpkg` | DS-01, DS-02, DS-03, DS-04 | ЗАПОЛНИТЬ | ЗАПОЛНИТЬ | см. sources.md |
| Население по районам | `manual/population_by_district.csv` | DS-05 Росстат | 7 | 16.12.2026 | ссылка на Росстат |
| Посты Башгидромета | `manual/bashgidromet_pnz.csv` | DS-04 | 4 (с координатами: ЗАПОЛНИТЬ) | ЗАПОЛНИТЬ | ссылка на Башгидромет |

Столбцы единого слоя станций: station_id, name, source, kind (official, amateur, unknown), parameters, last_seen, geometry.

## Подписи источников для карт и отчётов

- © участники OpenStreetMap
- OpenAQ (с указанием поставщика станции)
- Sensor.Community
- Башгидромет (Башкирское УГМС)
- Росстат

## Чего в репозитории быть не должно

- Ключей и токенов (OpenAQ и других)
- Файлов `data/raw/*`, кроме `.gitkeep`
- Данных из WAQI (источник отклонён из-за условий API)
