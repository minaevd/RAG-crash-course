# Интенсив по RAG

[English version](README.md)

Изучите Retrieval Augmented Generation (RAG, генерация с дополнением
результатами поиска) с самых основ: вы соберёте такую систему шаг за шагом
на чистом Python. Опыт в ИИ или машинном обучении не нужен. Если вы умеете
читать простой код на Python, вы справитесь.

## Что вы построите

Систему ответов на вопросы по небольшому набору документов о вымышленной
компании Aurora Dynamics. Вы задаёте вопросы вроде
«Сколько дней ежегодного отпуска положено сотрудникам?» и получаете ответы,
которые опираются на сами документы, с указанием источников.

Каждую часть вы сначала пишете сами: вызов LLM, создание эмбеддингов,
разбиение текста на фрагменты, поиск в векторной базе данных. И только в
самом конце вы увидите, как фреймворк (LangChain) оборачивает те же шаги.

## Структура курса

Проходите ноутбуки по порядку. Каждый опирается на предыдущий.

| № | Ноутбук | Что вы изучите | Colab |
|---|---------|----------------|-------|
| 1 | [01-what-is-rag.ipynb](notebooks_ru/01-what-is-rag.ipynb) | Почему LLM ошибаются на закрытых данных и как RAG это исправляет | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/01-what-is-rag.ipynb) |
| 2 | [02-calling-an-llm.ipynb](notebooks_ru/02-calling-an-llm.ipynb) | Первый вызов API, промпты, роли, температура | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/02-calling-an-llm.ipynb) |
| 3 | [03-embeddings.ipynb](notebooks_ru/03-embeddings.ipynb) | Как превратить текст в числа и измерить сходство | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/03-embeddings.ipynb) |
| 4 | [04-chunking.ipynb](notebooks_ru/04-chunking.ipynb) | Как разбить документы на фрагменты, с которыми может работать LLM | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/04-chunking.ipynb) |
| 5 | [05-vector-search.ipynb](notebooks_ru/05-vector-search.ipynb) | Хранение фрагментов и поиск по ним в ChromaDB | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/05-vector-search.ipynb) |
| 6 | [06-build-a-rag-pipeline.ipynb](notebooks_ru/06-build-a-rag-pipeline.ipynb) | Сборка всех частей в работающую RAG-систему | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/06-build-a-rag-pipeline.ipynb) |
| 7 | [07-rag-with-langchain.ipynb](notebooks_ru/07-rag-with-langchain.ipynb) | Тот же конвейер на LangChain, в разы короче | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/minaevd/RAG-crash-course/blob/main/notebooks_ru/07-rag-with-langchain.ipynb) |

Оригинальные ноутбуки на английском лежат в папке [notebooks/](notebooks/).

## С чего начать

### Быстрее всего: Google Colab

Нажмите любой значок «Open in Colab» в таблице выше. Ничего устанавливать
не нужно: первая ячейка с кодом в каждом ноутбуке сама ставит пакеты и
скачивает данные курса. Понадобится только ключ OpenAI API, сохранённый в
Colab Secrets (значок ключа на левой панели) под именем OPENAI_API_KEY с
включённым доступом для ноутбука (Notebook access). Подробности в
[SETUP.ru.md](SETUP.ru.md#запуск-в-google-colab).

### На своём компьютере

Следуйте инструкции [SETUP.ru.md](SETUP.ru.md). В ней описано всё, от
установки Python до получения ключа OpenAI API. Вся настройка занимает
около 15 минут.

Короткая версия, если у вас уже есть Python 3.10 или новее:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # затем вставьте свой ключ OpenAI API в .env
jupyter lab
```

## Стоимость

В ноутбуках используются gpt-4o-mini и text-embedding-3-small, самые
дешёвые модели OpenAI. Прохождение всего курса обычно стоит несколько
центов. Бесплатная альтернатива на Ollama (локальные модели, без ключа API)
описана в [SETUP.ru.md](SETUP.ru.md).

## Учебные данные

В папке [data_ru/](data_ru/) лежат шесть коротких документов об Aurora
Dynamics, вымышленной компании, которая делает роботов (английские
оригиналы находятся в [data/](data/)). Данные выдуманы намеренно: LLM
никогда не видела их при обучении, поэтому вы наглядно увидите, как RAG
превращает «Я не знаю» в правильный ответ со ссылкой на источник.

## Что не вошло в курс

Курс сосредоточен на основном цикле RAG. Когда закончите, вот естественные
темы для самостоятельного изучения: гибридный поиск, переранжирование
(reranking), переформулирование запросов (query rewriting), оценка качества
RAG (например, RAGAS) и агентный RAG.

## Лицензия

MIT. См. [LICENSE](LICENSE).
