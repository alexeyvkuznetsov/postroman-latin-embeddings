# Латинские тексты 450–750 гг. Устойчивость ближайшего окружения слов

Приложение к исследованию латинской лексики по материалам [Latin Text Archive](https://lta.bbaw.de/). В работе сопоставляются Word2Vec и FastText с архитектурами CBOW и Skip-gram. Для FastText CBOW дополнительно проверяется, как меняются связи между словами при повышении частотного порога с 5 до 50, разграничении частей речи и исключении сочинений Беды Достопочтенного.

## Материалы

Корпус состоит из 1 826 записей и насчитывает 4 468 666 словоупотреблений. Описание источников приведено в [описи](data/metadata.csv), исправления лемматизации — в [таблице поправок](data/applied.csv). Для воспроизведения расчётов в каталоге data должны находиться три файла данных.

| Файл | Содержание | Назначение |
|---|---|---|
| `corpus_plain.txt` | Леммы без меток частей речи, одна последовательность на строку | Обучение и подсчёт частот |
| `corpus_pos.txt` | Те же последовательности с метками частей речи, например populus@NN | Обучение двух моделей с разметкой POS |
| `vocab_pos.csv` | Частоты лемм с метками частей речи, столбцы token и count | Частоты и сопоставление Plain и POS |

Контрольные суммы файлов приведены в [описании корпуса](data/manifest.json). Правила использования материалов изложены в [сведениях об источниках](docs/DATA_LICENSE.md).

## Как прочитать результаты

Для просмотра достаточно открыть блокноты с сохранёнными таблицами и рисунками. Для повторного анализа опубликованных таблиц запускайте блокноты 02–05 сверху вниз с настройкой `FROM_MODELS = False`. Обучение в блокноте 01 для этого не требуется. Анализ использует каталог results, файл data/manifest.json, контрольный список, тематический список, исходный тест из evaluation и опись docs/training.json.

| Блокнот | Исследовательский вопрос | Основные результаты |
|---|---|---|
| [01_models](notebooks/01_models.ipynb) | Как создаются восемь серий по десять моделей? | [Журнал 80 запусков](results/runs.csv), [частоты](results/frequencies.csv) |
| [02_stability](notebooks/02_stability.ipynb) | Как выбор слов и частотный порог влияют на устойчивость окружения? | [300 лемм и весь словарь](results/analysis/stability.csv), [частотные группы](results/analysis/frequency_6.csv), [пороги](results/analysis/thresholds.csv) |
| [03_synonyms](notebooks/03_synonyms.ipynb) | На каких заданиях LiLa сказывается частота исходной леммы и синонима? | [Общие задания](results/analysis/lila_items.csv), [группы](results/analysis/lila_frequency.csv), [перекрёстная проверка](results/analysis/lila_cross.csv) |
| [04_terms](notebooks/04_terms.ipynb) | Какие связи сохраняются при повторном построении сети? | [71 термин](results/analysis/term_scores.csv), [сети](results/analysis/networks.csv), [связи](results/analysis/edges.csv) |
| [05_beda](notebooks/05_beda.ipynb) | Что меняется после исключения сочинений Беды? | [Опись исключённых записей](results/analysis/beda_documents.csv), [термины](results/analysis/beda_terms.csv), [соседи](results/analysis/beda_links.csv) |

В каталоге [figures](figures) для каждого рисунка есть PNG с разрешением 300 dpi и два векторных формата, PDF и SVG. Подписи помещены в блокнотах. [Описание расчётов](docs/METHODS.md) поясняет состав выборок, критерии отбора и ограничения интерпретации.

## Запуск в Windows

Блокноты рассчитаны на Python 3.12 и Gensim 4.4.0. В PowerShell из корневого каталога проекта выполните следующие команды для создания окружения и запуска JupyterLab.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PYTHONHASHSEED = "0"
.\.venv\Scripts\python.exe -m jupyterlab
```

Если окружение уже создано, достаточно обновить зависимости второй командой. Для обработки таблиц можно также использовать отдельное окружение с Python 3.12, pandas, NumPy, Matplotlib и JupyterLab.

## Повторный расчёт по моделям

При наличии всех 80 сохранённых файлов с индексом и карточками в runs, данных и файлов оценки установите `FROM_MODELS = True` в каждом из четырёх блокнотов 02–05. Выполняйте их по порядку. В блокноте 02 будут заново вычислены списки соседей. Блокноты 03–04 проверят синонимы и связи терминов. Блокнот 05 проверит состав источников и соберёт архив. Промежуточные файлы, копии представителей и архив LTA_results.zip записываются в папку recalculated. В этом режиме результаты обучения в runs и исходные таблицы results сохраняются. Загружайте только доверенные файлы Gensim.

При обычном запуске обновляются только производные таблицы results/analysis и рисунки figures. В блокнотах есть технические ячейки, которые в JupyterLab можно развернуть для проверки расчётов.

## Файлы моделей

[Опись обучения](docs/training.json) позволяет проверить, что журнал относится к зафиксированному набору из 80 запусков. В [таблице представителей](results/analysis/representatives.csv) указаны исходный файл запуска и его SHA-256. В формате Gensim каждая выбранная модель получает короткое имя. Для анализа векторов доступен также экспорт .vec. В полном пересчёте обе копии находятся в recalculated/models. Блокнот 01 создаёт все запуски и для анализа сохранённых результатов не используется.

| Конфигурация | Корпус | Порог | Выбранный запуск в runs | Имя представителя |
|---|---|---:|---|---|
| FastText CBOW | Plain | 5 | `ft_cbow_seed2.model` | `ft_cbow.model` |
| FastText Skip-gram | Plain | 5 | `ft_sg_seed5.model` | `ft_sg.model` |
| Word2Vec CBOW | Plain | 5 | `w2v_cbow_seed2.model` | `w2v_cbow.model` |
| Word2Vec Skip-gram | Plain | 5 | `w2v_sg_seed4.model` | `w2v_sg.model` |
| FastText CBOW | Plain | 50 | `ft_cbow_mc50_seed8.model` | `ft_cbow_mc50.model` |
| FastText CBOW | POS | 5 | `ft_cbow_pos_seed7.model` | `ft_cbow_pos.model` |
| FastText CBOW | POS | 50 | `ft_cbow_pos_mc50_seed1.model` | `ft_cbow_pos_mc50.model` |
| FastText CBOW | Plain без Беды | 5 | `ft_cbow_nobeda_seed3.model` | `ft_cbow_nobeda.model` |

Для анализа ближайших соседей и связей социально-политической лексики используем FastText CBOW. Для проверки редких слов и зависимости связей от архитектуры используем FastText Skip-gram. Оба представителя обучены на полном корпусе Plain при пороге 5. Остальные серии позволяют проверить роль реализации, частотного порога, части речи и состава источников.

## Пример поиска соседей

Ниже приведён пример запроса к представителю FastText CBOW из корневого каталога проекта после полного пересчёта.

```python
from gensim.models import KeyedVectors

vectors = KeyedVectors.load_word2vec_format("recalculated/models/ft_cbow.vec", binary=False)
print(vectors.most_similar("populus", topn=15))

pos = KeyedVectors.load_word2vec_format("recalculated/models/ft_cbow_pos_mc50.vec", binary=False)
print(pos.most_similar("populus@NN", topn=15))
```
