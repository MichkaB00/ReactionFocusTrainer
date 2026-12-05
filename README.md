## Що зроблено

У п’ятій лабораторній зробив тренажер реакції на ESP32 у Wokwi. Він передає результат через MQTT, а сайт показує його в історії та статистиці.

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

Зареєструйтеся або увійдіть на [127.0.0.1:8000](http://127.0.0.1:8000/). У другій вкладці термінала PyCharm вставте блок і введіть ID навпроти свого логіна:

```powershell
.\.venv\Scripts\python.exe manage.py shell -c "from django.contrib.auth.models import User; print(list(User.objects.values_list('id', 'username')))"
$env:FOCUS_MQTT_USER_ID = Read-Host 'Введіть ID свого користувача'
.\.venv\Scripts\python.exe mqtt_subscriber.py
```

У [Wokwi](https://wokwi.com/projects/new/esp32) скопіюйте `wokwi/sketch.ino` та `wokwi/diagram.json` у відповідні вкладки й додайте `PubSubClient` у **Library Manager**. Запустіть симуляцію і дочекайтеся повідомлення `MQTT connected.` у Serial Monitor. Натисніть зелену кнопку, дочекайтеся світла і натисніть ще раз.