## Розробник

Паламарчук Артем Вікторович, група 116м

## Що зроблено

У четвертій лабораторній додав десять тестів Django для перевірки реєстрації, доступу до кабінету, збереження результатів і статистики.

## Як запустити

Потрібен Python і запущений Docker Desktop. Відкрийте репозиторій у PyCharm і вставте весь блок у термінал PowerShell:

```powershell
& {
    $mongoName = 'focus-lab2-mongodb'
    $mongoVolume = 'focus-lab2-mongodb-data'
    $mongo = docker ps -aq --filter "name=^/$mongoName$"
    if ($LASTEXITCODE -ne 0) { return }

    if ($mongo) {
        $startOutput = docker start $mongo 2>&1
        if ($LASTEXITCODE -ne 0) {
            $container = docker inspect --format '{{json .}}' $mongo | ConvertFrom-Json
            $legacyPort = $container.HostConfig.PortBindings.'27017/tcp' | Where-Object {
                $_.HostIp -eq '127.0.0.1' -and $_.HostPort -eq '27017'
            }
            $dataVolume = $container.Mounts | Where-Object {
                $_.Name -eq $mongoVolume -and $_.Destination -eq '/data/db'
            }
            if (!$legacyPort -or !$dataVolume -or ($startOutput -join ' ') -notmatch 'ports are not available|port is already allocated|address already in use') {
                $startOutput | Out-Host
                return
            }

            Write-Host 'Порт 27017 зайнятий. Створюємо контейнер заново з тим самим томом MongoDB.'
            docker rm $mongo
            if ($LASTEXITCODE -ne 0) { return }
            $mongo = $null
        }
    }

    if (!$mongo) {
        docker run -d --name $mongoName -p '127.0.0.1::27017' -v "${mongoVolume}:/data/db" mongo:8.0
        if ($LASTEXITCODE -ne 0) { return }
    }

    $mongoEndpoint = docker port $mongoName '27017/tcp'
    if ($LASTEXITCODE -ne 0 -or $mongoEndpoint -notmatch '^127\.0\.0\.1:\d+$') {
        Write-Error 'Не вдалося визначити локальний порт MongoDB.'
        return
    }
    $env:MONGODB_URI = "mongodb://$mongoEndpoint/"
    cmd /c "(if not exist .venv\Scripts\python.exe python -m venv .venv) && .venv\Scripts\python.exe -m pip install -r requirements.txt && .venv\Scripts\python.exe manage.py migrate && .venv\Scripts\python.exe manage.py runserver"
}
```

Docker підбирає вільний локальний порт для нового контейнера. Блок передає його застосунку через `MONGODB_URI`. Якщо старий контейнер не запускається через зайнятий порт `27017`, блок створює його заново з тим самим томом даних.

Сайт відкривається за адресою [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

Для запуску тестів достатньо Python:

```powershell
cmd /c "(if not exist .venv\Scripts\python.exe python -m venv .venv) && .venv\Scripts\python.exe -m pip install -r requirements.txt && .venv\Scripts\python.exe manage.py test"
```
