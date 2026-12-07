# Сага, transactional outbox и идемпотентность

**База -** ДЗ-10, которое находится в соседней папке. Сервис A принимает задачу
(POST /jobs → 202), сервис B выполняет её, между ними RabbitMQ. Код
исходной версии не менялся.

Операция выполнить задачу от POST /jobs до результата, который
клиент видит в GET /jobs/{id}.

Участники:

* Сервис A - HTTP API с таблицей jobs отвечает за приём результатов.
* Сервис B - worker, таблица attempts.
* RabbitMQ - это транспорт и не участник саги
* Клиент вызывает API, в саге не участвует

A принимает задачу -> B берёт в работу -> B выполняет -> A применяет
результат. В успешном сценарии 4 шага и каждый это отдельная
транзакция в своей БД.

Статусы

|Статус|Где|Что означает|
|-|-|-|
|ACCEPTED|A|Задача создана, событие лежит в outbox или уже в очереди|
|RUNNING|A / B|B взял задачу, attempt в работ|
|COMPLETED|B|Результат посчитан и сохранён, A его ещё не применил|
|DONE|A|Результат применён, клиент видит его|
|FAILED|A / B|Выполнение не удалось, шаги скомпенсированы|
|CANCELLED|A|Задачу отменили до завершения|

COMPLETED - внутреннее состояние B. Клиент в это время видит RUNNING,
потому что результата в A ещё нет.

Сага

|#|Шаг|Локальная транзакция|Событие-факт|Компенсация|Видимое промежуточное состояние|
|-|-|-|-|-|-|
|1|A принимает задачу|INSERT INTO jobs(... status='ACCEPTED') + INSERT INTO outbox(JobAccepted)|JobAccepted|UPDATE jobs SET status='CANCELLED' (при ошибке B — FAILED) + JobCancelled|ACCEPTED: задача есть, но сообщение может быть ещё не в RabbitMQ, релей не успел|
|2|B берёт задачу в работу|INSERT INTO attempts(job\_id, status='RUNNING') (UNIQUE job\_id) + INSERT INTO outbox(JobStarted)|JobStarted|UPDATE attempts SET status='RELEASED' (при ошибке FAILED)|RUNNING: B занят, результата нет; клиент видит RUNNING после JobStarted|
|3|B выполняет задачу|UPDATE attempts SET status='COMPLETED', result=? + INSERT INTO processed(job\_id)` + INSERT INTO outbox(JobCompleted)|JobCompleted|UPDATE attempts SET status='FAILED', result=NULL + JobFailed|COMPLETED: результат лежит в B, A его ещё не применил; клиент всё ещё видит RUNNING|
|4|A применяет результат|UPDATE jobs SET status='DONE', result=? + INSERT INTO outbox(JobDone)|JobDone|UPDATE jobs SET status='FAILED', result=NULL + JobCompensated (письмо-извинение)|DONE: клиент видит результат; письмо об успехе может быть ещё не отправлено|



* Компенсация не удаляет данные, а переводит их в конечный статус. Так остаётся история, и повторная компенсация ничего не ломает.
* Компенсация шага N запускается, когда падает шаг N+1. Если B не смог
выполнить задачу, т.е.шаг 3 не закоммичен, B компенсирует шаг 2, освобождает
attempt и пишет JobFailed; A по JobFailed компенсирует шаг 1, т.е. ставит
FAILED или CANCELLED и отправляет письмо.
* В успешном сценарии компенсация шага 4 не вызывается, т.к. он последний. Она нужна для отмены или обнаружения ошибки уже после DONE
Если задачу отменили, пока B работал, A пишет JobCancelled; B отзывает
результат, т.е. компенсация шага 3 и освобождает attempt, компенсация шага 2.

### Схема (хореография)

!\[Сага: хореография](saga.png)

участников двое (A и B), сценарий линейный, ветвление одно, показывающее успех или ошибку выполнения. A реагирует на результаты, а B - на задачи. Общий сценарий явно описан таблицей и схемой. 

## Outbox

Где сейчас двойная запись

Сервис A, service\_a/main.py, create\_job:

```python
with JOBS\_LOCK:
    JOBS\[job\_id] = job       # 1. состояние
...
publish\_task(job\_id, topic)  # 2. событие
```

Это два разных хранилища, т.е. память процесса и RabbitMQ. Если процесс упадёт
между 1 и 2, задача останется в JOBS, а сообщения в очереди не будет, т.к.
задача навсегда в ACCEPTED. Если publish\_task бросит исключение, код
удалит задачу, но это ручная компенсация и при падении
процесса она не выполнится. Если брокер принял сообщение, а подтверждение
потерялось, код удалит задачу, хотя задача уже в очереди.

Сервис B, service\_b/worker.py, on\_task:

```python
ch.basic\_publish(... "JobCompleted" ...)  # 1. событие
processed.add(job\_id)                     # 2. память
ch.basic\_ack(...)                         # 3. подтверждение
```

Здесь нет сохранённого состояния, но публикация и
подтверждение это разные операции. Если publish прошёл, а процесс упал до
ack, RabbitMQ отдаст задачу повторно. processed - это set() в памяти и после перезапуска он пуст, поэтому B выполнит задачу ещё раз и опубликует
второй JobCompleted. Если упасть после processed.add, но до ack, после
перезапуска будет то же самое.

Сервис A, on\_result. статус меняется в памяти,
дедупликации по event id нет, есть только проверка status == "DONE".
После перезапуска состояние теряется, а повтор с другим статусом может
перезаписать финальный статус.

### Таблица outbox

В каждом сервисе своя SQLite-база и своя таблица outbox. SQLite выбран
специально, т.к. нужны настоящие транзакции и UNIQUE. Файл базы лежит в volume.

```sql
CREATE TABLE outbox (
    id           INTEGER PRIMARY KEY AUTOINCREMENT,
    event\_id     TEXT NOT NULL UNIQUE,   -- UUID события, ключ идемпотентности
    type         TEXT NOT NULL,          -- JobAccepted, JobStarted, ...
    payload      TEXT NOT NULL,          -- JSON с данными события
    created\_at   TEXT NOT NULL,
    published\_at TEXT                    -- NULL = ещё не опубликовано
);
```

* `id` — порядок событий (релей читает ORDER BY id).
* `event\_id` - UUID, генерируется один раз при создании события, по нему
получатель отличает дубль.
* `type` - по нему релей выбирает очередь.
* `payload` - JSON с данными события (job\_id, result, ...). Сам
event\_id и type релей кладёт в конверт при публикации, чтобы получатель
мог отличить дубль.
* `created\_at` - когда факт произошёл.
* `published\_at` - когда релей получил подтверждение брокера; NULL - ещё
не отправлено.

3.3. Факт и событие

Пример для шага 4, где A применяет результат:

```python
event\_id = str(uuid.uuid4())      # ключ идемпотентности события
payload = {"job\_id": job\_id, "completed\_at": now()}

with db:  # BEGIN ... COMMIT; при ошибке — ROLLBACK
    db.execute(
        "UPDATE jobs SET status='DONE', result=?, completed\_at=? "
        "WHERE id=? AND status IN ('ACCEPTED','RUNNING')",
        (result, now(), job\_id),
    )
    db.execute(
        "INSERT INTO outbox(event\_id, type, payload, created\_at) "
        "VALUES (?, 'JobDone', ?, ?)",
        (event\_id, json.dumps(payload, ensure\_ascii=False), now()),
    )
```

Если вторая вставка упадёт, откатится и первая. Не будет «статус
изменился, а события нет». Если процесс умрёт внутри with db, SQLite
откатит транзакцию. Событие появится в outbox только вместе с фактом.

То же самое в B.

### Релей

Это отдельный поток в каждом сервисе. Он не участвует в
бизнес-транзакции, а просто перекладывает готовые события из outbox в
RabbitMQ.

```python
QUEUE\_BY\_TYPE = {
    "JobAccepted": "tasks",
    "JobStarted": "results",
    "JobCompleted": "results",
    "JobFailed": "results",
    "JobCancelled": "tasks",
    "JobDone": "notifications",
    "JobCompensated": "notifications",
}

def relay():
    while True:
        try:
            rows = db.execute(
                "SELECT id, event\_id, type, payload FROM outbox "
                "WHERE published\_at IS NULL ORDER BY id LIMIT 100"
            ).fetchall()
            for row in rows:
                body = json.dumps(
                    {
                        "event\_id": row\["event\_id"],
                        "type": row\["type"],
                        "payload": json.loads(row\["payload"]),
                    },
                    ensure\_ascii=False,
                ).encode("utf-8")
                channel.basic\_publish(
                    exchange="",
                    routing\_key=QUEUE\_BY\_TYPE\[row\["type"]],
                    body=body,
                    properties=pika.BasicProperties(
                        delivery\_mode=2,
                        content\_type="application/json",
                    ),
                )  # confirm\_delivery() -> ждём подтверждения брокера
                db.execute(
                    "UPDATE outbox SET published\_at=? WHERE id=?",
                    (now(), row\["id"]),
                )
                db.commit()
        except Exception:
            log.exception("Релей: публикация не удалась, повторю")
        time.sleep(0.5)
```

Как работает:

1. Читает пачку неопубликованных WHERE published\_at IS NULL ORDER BY id LIMIT 100
2. Публикует конверт {event\_id, type, payload} в очередь по типу
события, с delivery\_mode=2 и подтверждением брокера
(confirm\_delivery).
3. Помечает published\_at только после подтверждения, отдельным
UPDATE + commit.
4. Если публикация упала , то published\_at остаётся NULL, релей повторит
через 0.5 с.

Если процесс упал между публикацией и UPDATE, событие уйдёт второй
раз. Доставка at-least-once, а от дублей спасает
идемпотентность получателя. 

Один релей на сервис, порядок событий сохраняется (ORDER BY id).

3.5. Схема outbox

!\[Outbox: одна транзакция и релей](outbox.png)

## Идемпотентность

Ключи

|Сервис|Ключ|Где хранится|Зачем|
|-|-|-|-|
|A|event\_id входящего события|processed(event\_id PRIMARY KEY)|Один и тот же JobCompleted / JobFailed не применяется дважды|
|B|job\_id задачи|processed(job\_id PRIMARY KEY) + attempts.job\_id UNIQUE|Одна задача не выполняется дважды|

event\_id генерируется при записи в outbox и не меняется при повторной
публикации. Поэтому релей может отправить событие дважды, а получатель
поймёт, что это дубль.

### Что будет при повторе

В сервис A:

1. A смотрит SELECT 1 FROM processed WHERE event\_id = ?`.
2. Если запись есть - это дубль. Пишет в лог, делает basic\_ack, ничего не
меняет. Второго DONE и второго письма не будет.
3. Если записи нет, то одна транзакция:

```sql
   INSERT INTO processed(event\_id, processed\_at) VALUES (?, ?);
   UPDATE jobs SET status='DONE', result=?, completed\_at=?
     WHERE id=? AND status IN ('ACCEPTED','RUNNING');
   -- если UPDATE затронул строку:
   INSERT INTO outbox(... 'JobDone' ...);
   ```

4. Если UPDATE не затронул ни одной строки, но событие
всё равно помечается обработанным и подтверждается. Это проверка
статуса и финальный статус нельзя перезаписать.
5. Если дубль пришёл с другим event\_id, processed его не поймает, но WHERE status IN (...)
вернёт 0 строк и второй раз DONE не наступит.

JobStarted - такой же идемпотентный обработчик.processed(event\_id) +
UPDATE jobs SET status='RUNNING' WHERE id=? AND status='ACCEPTED'. Если
задача уже DONE или FAILED, поздний JobStarted не откатывает статус
назад.

В сервис B:

B не потребляет JobCompleted, он его создаёт. В очереди tasks B
понимает два типа, а именно JobAccepted (выполнить) и JobCancelled (отменить). Если придёт что-то другое , B пишет в лог и делает ack, ничего не
выполняя.

Настоящий повтор для B - это повторная доставка задачи JobAccepted:

1. B смотрит SELECT 1 FROM processed WHERE job\_id = ?.
2. Если запись есть, то задача уже обработана, ack, без 2.5 секунд и без второго JobCompleted.
3. Если записи нет, B делает INSERT INTO attempts ... ON CONFLICT(job\_id) DO UPDATE SET status='RUNNING', started\_at=? WHERE attempts.status = 'RUNNING'. Если строка не обновилась, уже
COMPLETED, RELEASED или FAILED, это дубль или отменённая задача ack. Если обновилась, то прошлая попытка не завершилась, можно выполнять заново.
4. После работы одна транзакция: UPDATE attempts SET status='COMPLETED' + INSERT INTO processed(job\_id) + INSERT INTO outbox('JobCompleted'), потом ack.

Если работа упала с ошибкой, B в одной транзакции пишет
attempts.status='FAILED', processed(job\_id) и outbox('JobFailed'), затем ack. Поэтому повторная доставка уже упавшей задачи не запускает её заново.

Если B упал после коммита, но до ack, RabbitMQ отдаст задачу снова.
Если B упал до коммита, задача выполнится заново, а processed и outbox запишутся одной транзакцией.

### 

В A та же схема, что с JobCompleted: processed(event\_id) -> дубль игнорируется. UPDATE jobs SET status='FAILED' WHERE id=? AND status IN ('ACCEPTED','RUNNING') -> если задача уже DONE,
поздний FAILED не перезапишет успех, если уже FAILED, второй раз ничего не произойдёт. Если JobFailed пришёл после DONE, A логирует поздний FAILED и подтверждает.

В B: JobFailed - это событие B, а не команда. Если оно придёт в B, тип не JobAccepted и не JobCancelled -> лог + ack.

