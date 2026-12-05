## Що зроблено

У першій лабораторній зробив сайт «Фокус» із реєстрацією, особистим кабінетом і двома тренуваннями: на швидкість реакції та концентрацію уваги.

## Як запустити

Завантажте гілку `lab1` з GitHub, відкрийте репозиторій у PyCharm і вставте команду в термінал проєкту. Для запуску потрібен Python.

```powershell
cmd /c "(if not exist .venv\Scripts\python.exe python -m venv .venv) && .venv\Scripts\python.exe -m pip install -r requirements.txt && .venv\Scripts\python.exe manage.py migrate && .venv\Scripts\python.exe manage.py runserver"
```

Сайт відкривається за адресою [http://127.0.0.1:8000/](http://127.0.0.1:8000/).

