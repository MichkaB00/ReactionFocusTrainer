## Що зроблено

У другій лабораторній додав збереження результатів тренувань у MongoDB та їх перегляд в особистому кабінеті.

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
