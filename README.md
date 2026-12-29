# Латинские тексты 450–750 гг. Устойчивость ближайшего окружения слов

Приложение к исследованию латинской лексики по материалам [Latin Text Archive](https://lta.bbaw.de/). В работе сопоставляются Word2Vec и FastText с архитектурами CBOW и Skip-gram. Для FastText CBOW дополнительно проверяется, как меняются связи между словами при повышении частотного порога с 5 до 50, разграничении частей речи и исключении сочинений Беды Достопочтенного.

## Материалы

Корпус состоит из 1 826 записей и насчитывает 4 468 666 словоупотреблений. Описание источников приведено в [описи](data/metadata.csv), исправления лемматизации — в [таблице поправок](data/applied.csv). Для воспроизведения расчётов в каталоге data должны находиться три файла данных.

| Файл | Содержание | Назначение |
|---|---|---|
| `corpus_plain.txt` | Леммы без меток частей речи, одна последовательность на строку | Обучение и подсчёт частот |
| `corpus_pos.txt` | Те же последовательности с метками частей речи, например populus@NN | Обучение двух моделей с разметкой POS |
| `vocab_pos.csv` | Частоты лемм с метками частей речи, столбцы token и count | Формирование контрольных выборок |

Контрольные суммы файлов приведены в [описании корпуса](data/manifest.json). Правила использования материалов изложены в [сведениях об источниках](docs/DATA_LICENSE.md).

## Порядок работы

Блокноты рассчитаны на Python 3.12 и Gensim 4.4.0. В PowerShell из корневого каталога проекта выполните следующие команды для создания окружения и запуска JupyterLab.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PYTHONHASHSEED = "0"
.\.venv\Scripts\python.exe -m jupyterlab
```

Выполняйте блокноты по порядку, в каждом запускайте ячейки сверху вниз. Настройки находятся в самих блокнотах.

| Блокнот | Задача | Основные таблицы в results |
|---|---|---|
| [01_models](notebooks/01_models.ipynb) | Обучение на готовом корпусе. Семь конфигураций на полном материале и одна без Беды, по десять запусков | runs.csv, frequencies.csv |
| [02_stability](notebooks/02_stability.ipynb) | Оценка устойчивости на 300 леммах, на 600 леммах и по всему словарю. Выбор представителей и сопоставление конфигураций | stability.csv, selected.csv, thresholds.csv, comparisons.csv |
| [03_synonyms](notebooks/03_synonyms.ipynb) | Проверка восьми представителей на заданиях LiLa | LiLa.csv, LiLa_common.csv |
| [04_terms](notebooks/04_terms.ipynb) | Анализ 72 социально-политических лемм по всем запускам | term_stability.csv, neighbors.csv, term_cosines.csv |

После выполнения четвёртого блокнота архив `LTA_results.zip` содержит таблицы и параметры обучения. Тексты и обученные модели хранятся отдельно.

## Файлы моделей

Все 80 запусков хранятся в runs. Число после seed обозначает начальное значение генератора случайных чисел. В папке models находятся восемь представителей в формате Gensim (.model) и текстовом формате векторов (.vec). Таблица selected.csv связывает каждую итоговую модель с конкретным запуском.

| Конфигурация | Корпус | Порог | Пример в runs | Представитель в models |
|---|---|---:|---|---|
| FastText CBOW | Plain | 5 | `ft_cbow_seed2.model` | `ft_cbow.model` |
| FastText Skip-gram | Plain | 5 | `ft_sg_seed2.model` | `ft_sg.model` |
| Word2Vec CBOW | Plain | 5 | `w2v_cbow_seed2.model` | `w2v_cbow.model` |
| Word2Vec Skip-gram | Plain | 5 | `w2v_sg_seed2.model` | `w2v_sg.model` |
| FastText CBOW | Plain | 50 | `ft_cbow_mc50_seed2.model` | `ft_cbow_mc50.model` |
| FastText CBOW | POS | 5 | `ft_cbow_pos_seed2.model` | `ft_cbow_pos.model` |
| FastText CBOW | POS | 50 | `ft_cbow_pos_mc50_seed2.model` | `ft_cbow_pos_mc50.model` |
| FastText CBOW | Plain без Беды | 5 | `ft_cbow_nobeda_seed2.model` | `ft_cbow_nobeda.model` |

## Сравнение порогов

В таблице `results/thresholds.csv` каждая строка относится к одной выборке и одному представлению корпуса. Сравните J5_common и J50_common. Эти оценки получены на одних и тех же запросах при одинаковом круге возможных соседей. Сопоставление J5_own и J5_common показывает, что меняется при ограничении поиска без переобучения модели.

Ниже приведён пример запроса к представителю FastText CBOW из корневого каталога проекта.

```python
from gensim.models import KeyedVectors

vectors = KeyedVectors.load_word2vec_format("models/ft_cbow.vec", binary=False)
print(vectors.most_similar("populus", topn=15))

pos = KeyedVectors.load_word2vec_format("models/ft_cbow_pos_mc50.vec", binary=False)
print(pos.most_similar("populus@NN", topn=15))
```

Подробнее об интерпретации таблиц см. в [описании методики](docs/METHODS.md).
