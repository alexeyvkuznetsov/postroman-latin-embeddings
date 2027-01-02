# Путеводитель по результатам

Номер папки в `results` совпадает с номером блока расчётов. Файлы CSV читаются с кодировкой UTF-8 с BOM, разделитель — запятая, десятичный знак — точка. В латинских словах последовательность букв `NA` может быть частью записи. В Python таблицы читаются с `keep_default_na=False`. Для полей, не применимых к данному методу, оставлена пустая ячейка.

## С чего начать

| Исследовательский вопрос | Таблица | Наблюдение |
|---|---|---|
| Как распределены источники? | [Периоды](../results/00_corpus/corpus_period.csv), [авторы](../results/00_corpus/corpus_authors.csv), [жанры](../results/00_corpus/corpus_genres.csv) | Группа записей LTA |
| Какие модели участвовали? | [Обучение](../results/01_training/training_primary.csv), [контрольные серии](../results/05_controls/training_controls.csv) | Файл одной модели |
| Как формировались группы? | [Разбиения](../results/02_methods/partitions.csv), [состав выборок](../results/02_methods/queries.csv) | Разбиение или лемма |
| Какая модель представляет серию? | [А1 и А2](../results/02_methods/representatives.csv), [оценки кандидатов](../results/02_methods/selection.csv) | Серия и способ. Полная серия обозначена `full` |
| Сколько соседей сохраняется? | [Обзор 16 вариантов](../results/03_assessment/overview.csv), [разбиения](../results/02_methods/splits.csv), [запросы](../results/02_methods/by_query.csv) | Среднее, отдельное разбиение или запрос |
| Согласуются ли Б и В? | [Все пары способов](../results/02_methods/agreement.csv), [разности по разбиениям](../results/03_assessment/B_vs_V_splits.csv) | Совпадение двух полных списков или разница показателей устойчивости |
| Какова роль частоты? | [Весь словарь](../results/02_methods/word_stability.csv), [частотные группы](../results/03_assessment/frequency.csv), [сводные способы](../results/03_assessment/frequency_summary.csv) | Индивидуальные модели или группы по 12 |
| Как выполнены задания LiLa? | [Ответы](../results/02_methods/answers.csv), [точность](../results/03_assessment/lila.csv), [пары](../results/03_assessment/lila_pairs.csv) | Задание, способ или пара способов |
| Насколько устойчив результат выравнивания? | [Смена образца](../results/02_methods/sensitivity.csv), [продление](../results/04_models/convergence.csv), [отдельные запросы](../results/04_models/convergence_terms.csv) | Сравнение с решением при основном лимите |
| Как изменился корпус? | [Исключённые документы](../results/00_corpus/excluded_documents.csv), [частоты терминов](../results/06_sensitivity/corpus_composition.csv) | Документ или корпус |
| Как изменились списки? | [Итог исключений](../results/06_sensitivity/comparison_controls.csv), [каждый термин](../results/06_sensitivity/control_terms.csv), [списки разной длины](../results/06_sensitivity/short_lists.csv) | Сопоставление с полным корпусом на общем словаре |
| Зависит ли величина изменения от потери употреблений? | [Разности по леммам](../results/06_sensitivity/paired_by_term.csv), [сводка](../results/06_sensitivity/paired_summary.csv) | Два исключения для одной леммы |
| Как соотносятся результаты с LatinISE? | [Рабочая модель](../results/07_latinise/latinise_primary.csv), [остальные модели](../results/07_latinise/latinise_overview.csv), [произведения](../results/07_latinise/latinise_source_comparison.csv) | Списки одинаковой длины для трёх лемм |

## Как читать списки

[Соседи полной серии](../results/02_methods/neighbors.csv) содержат 17 040 строк. Выберите `series = cbow_pos`, `method = V` и нужную `lemma`. Номер `rank` относится к словарю данной серии. Столбец `individual_hits` показывает, в скольких из 25 моделей кандидат входил в первые 15. Для *ciuitas*, *pontifex* и *potestas* в сравнении с LatinISE учитывается только начало списка.

В [списках для источниковедческой проверки](../results/05_controls/control_neighbors_gpa.csv) даже для полного корпуса кандидаты ограничены пересечением трёх словарей. Для способа Б списки доступны [отдельно](../results/05_controls/control_neighbors.csv). Обозначение `cbow_pos__beda` означает исключение Беды, `cbow_pos__control` — исключение двух комментариев.

## Обозначения

| Поле | Смысл |
|---|---|
| `common15`, `J15`, `RBO15` | Число общих слов из 15, коэффициент Жаккара, сходство с учётом рангов |
| `J15_loo` | Исключение проверяемой леммы из отбора представителя А1 или А2 |
| `J15_matched` | Поиск на сопоставимом словаре plain и POS |
| `network_J` | Жаккар для направленных связей внутри тематической сети |
| `cosine_MAE`, `cosine_rho` | Среднее абсолютное расхождение и корреляция Спирмена по 2 485 парам |
| `n_common`, `hits_common` | Число общих заданий LiLa и число верных ответов |
| `seed` | Номер индивидуальной модели. Для Б и В в сводке поле пустое |
| `loss_difference_pp` | Разность долей потерянных употреблений в процентных пунктах. Из первого исключения (Беда) вычитается второе |
| `lost_Б`, `lost_В` | Насколько больше соседей потеряно при исключении Беды по сравнению с исключением комментариев |

## Рисунки

Для каждого рисунка имеются файлы PNG и SVG. [Состав корпуса](../figures/corpus_composition.png) · [Четыре способа](../figures/stability.png) · [Частота во всём словаре](../figures/frequency_dictionary.png) · [Частота контрольных лемм](../figures/frequency.png) · [Сходимость](../figures/convergence.png) · [Исключение источников](../figures/checks.png) · [Потери употреблений и соседей](../figures/paired.png) · [LatinISE](../figures/latinise.png) · [Доли произведений](../figures/latinise_sources.png).
