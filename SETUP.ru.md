# Настройка

[English version](SETUP.md)

Это руководство проведёт вас от чистого компьютера до запуска ноутбуков.
Выполняйте его сверху вниз. Оно подходит для macOS, Windows и Linux.

## 1. Установите Python

Нужен Python 3.10 или новее.

Проверьте, какая версия у вас стоит. Откройте терминал (macOS: приложение
Terminal, Windows: PowerShell) и выполните:

```bash
python3 --version
```

В Windows используйте:

```powershell
python --version
```

Если версия 3.10 или выше, переходите к шагу 2.

Если нет:

- macOS: установите с https://www.python.org/downloads/ или через Homebrew:

  ```bash
  brew install python
  ```

- Windows: установите с https://www.python.org/downloads/ и в установщике
  отметьте галочку «Add python.exe to PATH».

- Linux (Debian/Ubuntu):

  ```bash
  sudo apt update && sudo apt install python3 python3-venv python3-pip
  ```

## 2. Скачайте код

Если у вас есть git:

```bash
git clone https://github.com/minaevd/RAG-crash-course.git
cd RAG-crash-course
```

Если git нет, скачайте репозиторий с GitHub как ZIP-архив (зелёная кнопка
«Code», затем «Download ZIP»), распакуйте его и откройте терминал в
распакованной папке.

## 3. Создайте виртуальное окружение

Виртуальное окружение держит пакеты этого курса отдельно от остальной
системы.

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Теперь приглашение командной строки должно начинаться с (.venv). В каждом
новом терминале окружение нужно активировать заново.

## 4. Установите пакеты

```bash
pip install -r requirements.txt
```

Будут установлены Jupyter, OpenAI SDK, ChromaDB и LangChain. Это может
занять несколько минут.

## 5. Получите ключ OpenAI API

1. Зарегистрируйтесь на https://platform.openai.com
2. Пополните баланс на небольшую сумму (5 долларов более чем достаточно).
3. Откройте https://platform.openai.com/api-keys и создайте новый ключ.
4. Скопируйте ключ. Он начинается с sk-.

Теперь сохраните ключ в файл .env в папке проекта:

```bash
cp .env.example .env
```

Откройте .env в любом редакторе и замените заглушку на свой настоящий ключ:

```
OPENAI_API_KEY=sk-...ваш настоящий ключ...
```

Файл .env указан в .gitignore, поэтому ваш ключ никогда не попадёт в git.

## 6. Запустите Jupyter

```bash
jupyter lab
```

Откроется браузер. На левой панели перейдите в папку notebooks_ru и
откройте 01-what-is-rag.ipynb. Ячейки запускаются сочетанием Shift+Enter.

Вот и всё. Можно начинать.

## Бесплатная альтернатива: Ollama вместо OpenAI

Если вы не хотите пользоваться ключом API, модели можно запускать локально
через Ollama. Это бесплатно, но нужен достаточно современный компьютер
(от 8 ГБ оперативной памяти), а небольшие локальные модели отвечают хуже.

1. Установите Ollama с https://ollama.com/download
2. Скачайте чат-модель и модель эмбеддингов:

   ```bash
   ollama pull llama3.2
   ollama pull nomic-embed-text
   ```

3. В каждом ноутбуке найдите ячейку «Альтернатива: Ollama». В ней показаны
   одна или две строки, которые нужно поменять. Секрет в том, что Ollama
   поднимает на вашем компьютере API, совместимый с OpenAI, поэтому тот же
   код на Python работает, просто с другим базовым URL.

## О ChromaDB

ChromaDB это векторная база данных, которая используется в ноутбуках с 05
по 07. Ноутбуки работают с ней во встроенном режиме: это просто пакет
Python (установлен на шаге 4), который хранит данные в локальной папке
chroma_db. Отдельно ничего устанавливать и запускать не нужно.

Необязательно: ChromaDB можно запустить и как отдельный сервер в Docker.
Так её разворачивают для настоящего приложения, которым пользуется много
людей:

```bash
docker run -d -p 8000:8000 chromadb/chroma
```

После этого подключайтесь через chromadb.HttpClient(host="localhost", port=8000)
вместо chromadb.PersistentClient(...). Для этого курса встроенного режима
вполне достаточно, так что Docker совершенно не обязателен.

## Решение проблем

- «command not found: python3» в Windows: везде используйте python
  вместо python3.
- «Activate.ps1 cannot be loaded because running scripts is disabled»:
  один раз выполните в PowerShell:

  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

- Jupyter открывается, но ячейки падают с ошибкой «No module named openai»:
  ноутбук использует не ваше виртуальное окружение. Закройте Jupyter,
  активируйте окружение (шаг 3) и запустите jupyter lab из того же
  терминала.
- Ошибки OpenAI с упоминанием «insufficient_quota»: на счёте нет средств.
  Пополните баланс на странице биллинга OpenAI.
