## Що зроблено

У четвертій лабораторній додав десять тестів Django для перевірки реєстрації, доступу до кабінету, збереження результатів і статистики.

## Як запустити

Потрібен Python і запущений Docker Desktop. Відкрийте репозиторій у PyCharm і вставте весь блок у термінал PowerShell:

```powershell
& {
    $mongo = docker ps -aq --filter 'name=^/focus-lab2-mongodb$'
    if ($LASTEXITCODE -ne 0) { return }

    if ($mongo) {
        docker start focus-lab2-mongodb
    } else {
        docker run -d --name focus-lab2-mongodb -p 127.0.0.1:27017:27017 -v focus-lab2-mongodb-data:/data/db mongo:8.0
    }
    if ($LASTEXITCODE -ne 0) { return }

    cmd /c "(if not exist .venv\Scripts\python.exe python -m venv .venv) && .venv\Scripts\python.exe -m pip install -r requirements.txt && .venv\Scripts\python.exe manage.py migrate && .venv\Scripts\python.exe manage.py runserver"
}
```

Сайт відкривається за адресою [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

Для запуску тестів достатньо Python:

```powershell
cmd /c "(if not exist .venv\Scripts\python.exe python -m venv .venv) && .venv\Scripts\python.exe -m pip install -r requirements.txt && .venv\Scripts\python.exe manage.py test"
```

[Відео захисту](https://drive.google.com/file/d/1ImK1MhD4Z5LI3iAogHezg0w8TRFs21da/view?usp=sharing)
