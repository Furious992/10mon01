# Домашнее задание: 13. Системы мониторинга Перцев Максим

## Цель работы
Разобраться с базовыми принципами мониторинга, метриками, моделями сбора данных (push/pull) и на практике развернуть стек мониторинга TICK (Telegraf + InfluxDB + Chronograf + Kapacitor) с помощью Docker и Docker Compose.

---

## 1. Минимальный набор метрик для проекта

По условию:
- есть HTTP-сервис,
- сервис выполняет вычисления (нагрузка на CPU),
- результаты сохраняются на диск.

Минимальный набор метрик, который я бы вывел в мониторинг:

### Метрики приложения (HTTP)
- **RPS (Requests Per Second)** — чтобы понимать текущую нагрузку.
- **Latency (p50 / p95 / p99)** — чтобы видеть не только среднее время ответа, но и “хвосты”.
- **HTTP-коды ответов (2xx / 3xx / 4xx / 5xx)** — чтобы отслеживать ошибки и качество сервиса.

### Метрики CPU
- **CPU usage (%)** — так как вычисления активно используют процессор.
- **Load Average (1m / 5m / 15m)** — показывает, есть ли очередь на выполнение задач.

### Память
- **RAM used / available**
- **Swap usage**
Это позволяет избежать ситуаций с OOM (Out Of Memory) и деградацией производительности.

### Диск
- **Свободное место на диске** — критично, так как отчёты пишутся на диск.
- **Disk IO (latency / iops)** — при перегрузке диска сервис может “тормозить”.
- **Inodes free** — можно исчерпать inodes даже при наличии свободного места.

---

## 2. Как объяснить менеджеру продуктовые метрики и SLA

Менеджеру обычно непонятны термины вроде RAM, inodes или Load Average.  
Поэтому вместо технических метрик я бы предложил продуктовые показатели:

- **Доступность сервиса (%)**
  - Например: “сервис доступен 99.95% времени”.
- **Скорость работы**
  - p95 latency: “95% запросов обрабатываются быстрее 200 мс”.
- **Качество сервиса**
  - Процент ошибок (5xx),
  - Количество неуспешных операций.
- **Error budget**
  - Сколько “бюджета ошибок” уже потрачено за период.

А технические метрики (CPU, RAM, disk и т.д.) оставить для технического дашборда команды.

---

## 3. Нет бюджета на систему логирования, но разработчикам нужны ошибки

Если нет возможности развернуть полноценную систему логирования (ELK/EFK), можно сделать минимально рабочее решение:

- Настроить вывод логов ошибок в `stdout/stderr`.
- Использовать `logrotate`, чтобы логи не заполняли диск.
- Сделать простой скрипт или cron-задачу, которая ищет в логах:
  - `ERROR`
  - `Exception`
  - `Traceback`
  и отправляет найденные ошибки в:
  - Telegram,
  - Slack,
  - Email.
- Дополнительно настроить алерты в мониторинге на:
  - рост 5xx,
  - рост latency,
  - падение RPS.

---

## 4. Почему SLA = 2xx / all не поднимается выше 70%

Если нет ответов 4xx и 5xx, но показатель всё равно низкий, значит в `all_requests` попадают:

- **3xx (редиректы, 304 Not Modified)**  
- Запросы без кода ответа (таймауты, обрывы соединения)

Поэтому формула некорректна. Обычно используют:
- `(2xx + 3xx) / all_requests`
или
- `1 - (5xx / all_requests)` — если оценивается именно надёжность сервиса.

---

## 5. Pull vs Push модели мониторинга

### Pull (например, Prometheus)
Плюсы:
- Мониторинг сам опрашивает targets.
- Проще контролировать частоту сбора.
- Если target не отвечает — это сразу видно.

Минусы:
- Нужно, чтобы мониторинг мог достучаться до сервиса по сети.
- Сложнее работать с NAT, приватными сетями и batch-задачами.

### Push
Плюсы:
- Удобно для временных задач (job), NAT, закрытых сетей.
- Источник сам отправляет метрики.

Минусы:
- Сложнее понять, что источник “умер”.
- Нужно следить за буферизацией и перегрузкой при большом потоке данных.

---

## 6. Push / Pull / гибридные системы

| Система         | Модель        |
|----------------|---------------|
| Prometheus     | Pull (есть Pushgateway как дополнение) |
| TICK stack     | Push (Telegraf отправляет метрики в InfluxDB) |
| Zabbix         | Гибрид (active и passive checks) |
| VictoriaMetrics| Гибрид (поддерживает pull и push) |
| Nagios         | В основном Pull, но есть пассивные проверки |

---

# Практическая часть: развёртывание TICK-стека

## Запуск sandbox от InfluxData

```bash
cd ~
git clone https://github.com/influxdata/sandbox.git
cd sandbox

cp .env-latest .env
docker compose up -d --build
docker compose ps -a
```

```bash
cat docker-compose.yml
version: '3'
services:
  influxdb:
    # Full tag list: https://hub.docker.com/r/library/influxdb/tags/
    build:
      context: ./images/influxdb/
      dockerfile: ./${TYPE}/Dockerfile
      args:
        INFLUXDB_TAG: ${INFLUXDB_TAG}
    image: "influxdb"
    volumes:
      # Mount for influxdb data directory
      - ./influxdb/data:/var/lib/influxdb:Z
      # Mount for influxdb configuration
      - ./influxdb/config/:/etc/influxdb/:Z
    ports:
      # The API for InfluxDB is served on port 8086
      - "8086:8086"
      - "8082:8082"
      # UDP Port
      - "8089:8089/udp"

  telegraf:
    # Full tag list: https://hub.docker.com/r/library/telegraf/tags/
    build:
      context: ./images/telegraf/
      dockerfile: ./${TYPE}/Dockerfile
      args:
        TELEGRAF_TAG: ${TELEGRAF_TAG}
    image: "telegraf"
    user: "0:0"
    privileged: true
    group_add:
    - "124"
    environment:
      HOSTNAME: "telegraf-getting-started"
    # Telegraf requires network access to InfluxDB
    links:
      - influxdb
    volumes:
      # Mount for telegraf configuration
      - ./telegraf/:/etc/telegraf/:Z
      # Mount for Docker API access
      - /var/run/docker.sock:/var/run/docker.sock:Z
    depends_on:
      - influxdb

  kapacitor:
  # Full tag list: https://hub.docker.com/r/library/kapacitor/tags/
    build:
      context: ./images/kapacitor/
      dockerfile: ./${TYPE}/Dockerfile
      args:
        KAPACITOR_TAG: ${KAPACITOR_TAG}
    image: "kapacitor"
    volumes:
      # Mount for kapacitor data directory
      - ./kapacitor/data/:/var/lib/kapacitor:Z
      # Mount for kapacitor configuration
      - ./kapacitor/config/:/etc/kapacitor/:Z
    # Kapacitor requires network access to Influxdb
    links:
      - influxdb
    ports:
      # The API for Kapacitor is served on port 9092
      - "9092:9092"

  chronograf:
    # Full tag list: https://hub.docker.com/r/library/chronograf/tags/
    build:
      context: ./images/chronograf
      dockerfile: ./${TYPE}/Dockerfile
      args:
        CHRONOGRAF_TAG: ${CHRONOGRAF_TAG}
    image: "chrono_config"
    environment:
      RESOURCES_PATH: "/usr/share/chronograf/resources"
    volumes:
      # Mount for chronograf database
      - ./chronograf/data/:/var/lib/chronograf/:Z
    links:
      # Chronograf requires network access to InfluxDB and Kapacitor
      - influxdb
      - kapacitor
    ports:
      # The WebUI for Chronograf is served on port 8888
      - "8888:8888"
    depends_on:
      - kapacitor
      - influxdb
      - telegraf

  documentation:
    build:
      context: ./documentation
    ports:
      - "3010:3000"

```

![img](https://github.com/Furious992/10mon01/blob/main/ps-a.png)
![img](https://github.com/Furious992/10mon01/blob/main/chronograf.png)
![img](https://github.com/Furious992/10mon01/blob/main/cpu-usage_system.png)
![img](https://github.com/Furious992/10mon01/blob/main/measurements-docker.png) 
