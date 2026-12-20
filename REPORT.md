# Итоговый отчёт по лабораторной работе `pipeline-lab`

**Выполнила:** Полина  
**Репозиторий:** [pnchtlooo/pipeline-lab](https://github.com/pnchtlooo/pipeline-lab)

**Цель работы:** настроить сквозной пайплайн от коммита до деплоя Flask-приложения. GitHub Actions проверяет код, собирает и сканирует образ, публикует его в GHCR и запускает smoke-тест. Artifactory кэширует образы из GHCR и хранит версии для staging и release. Docker Compose развёртывает выбранную версию.

## Занятие 1. От коммита до деплоя

### Шаг 0. Подготовка

Создала репозиторий и настроила доступ к GHCR. Подняла JFrog Container Registry и PostgreSQL через Docker Compose. Оба контейнера получили статус `healthy`. PostgreSQL принимал подключения, JFrog отвечал HTTP 200 на проверку состояния через порт 8082 и на запрос к API через 8081.

![Начальный коммит 7a1a0f5](отчет/png/l1-00-initial-commit.png)

*Рис. 1. Страница начального коммита. Отдельного снимка пустого репозитория в материалах нет.*

### Шаги 1–3. Локальные проверки, первый CI и сборка образа

Локально запустила `ruff` и `pytest`. Все три теста прошли. При ручном запуске Flask маршрут `/` вернул информацию о сервисе и версию `dev`, а `/health` вернул `{"status":"ok"}`. Локальный прогон позволяет поймать ошибки до пуша, а CI повторяет проверку для каждого изменения в общей ветке.

В GitHub Actions настроила задачу `lint-test` с установкой зависимостей, запуском `ruff` и `pytest`. Затем добавила задачу `docker`, которая запускается после `lint-test`. При сборке передавала SHA коммита в `APP_VERSION` и использовала его в теге образа. [Первый зелёный CI](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50636973445) · [Прогон со сборкой Docker](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50637733921)

![Первый успешный запуск lint-test](отчет/png/l1-02-first-ci.png)

*Рис. 2. Зелёный запуск lint-test. Строка `3 passed` доступна в развёрнутом шаге pytest по ссылке на прогон.*

### Шаг 4. Сканирование Trivy

Добавила Trivy между сборкой и публикацией. На этом этапе сканирование проверяло уровень `CRITICAL`, а `exit-code: "1"` останавливал пайплайн при находках. После проверки старого образа заменила базовый `python:3.8-slim` на `python:3.14-slim`. Повторный прогон прошёл. [Отчёт Trivy в красном прогоне](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50638439163) · [Зелёный прогон](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50638892647)

![Зелёный прогон после обновления базового образа](отчет/png/l1-04-trivy-green.png)

*Рис. 3. Зелёный прогон после обновления базового образа. Скриншот красного шага с таблицей находок нужно добавить из указанного прогона.*

### Шаг 5. Публикация в GHCR

Настроила вход в GHCR с автоматическим `GITHUB_TOKEN` и правом `packages: write`. Публикация через `docker/build-push-action` выполнялась после Trivy. Сделала пакет `pipeline-lab` публичным. На этом этапе у образа было два тега, `latest` и `dcb13c3b96d1c9c8c94ee54142c3c882607f1c03`.

![Публичный пакет в GHCR с двумя тегами](отчет/png/l1-05-ghcr.png)

*Рис. 4. Страница пакета в GHCR.*

### Шаги 6–7. Artifactory и деплой

Приняла EULA в JFrog. Создала удалённый Docker-репозиторий `docker-ghcr` с источником `https://ghcr.io` и виртуальный репозиторий `docker`. Скачала образ через `localhost:8081/docker/pnchtlooo/pipeline-lab:latest`. На Mac указала `platform: linux/amd64`, поскольку у образа отсутствовал манифест `linux/arm64`.

Приложение запустила через `docker-compose.deploy.yml`:

```text
GET /health  {"status":"ok"}
GET /        {"service":"demo-app","version":"dcb13c3b96d1c9c8c94ee54142c3c882607f1c03"}
Compose      demo-app   Up
```

![Первый деплой через Artifactory и состояние контейнера](отчет/png/l1-07-deploy.png)

*Рис. 5. Ответы приложения и результат `docker compose -f docker-compose.deploy.yml ps`.*

## Занятие 2. Самостоятельные задания

### Задание 1. Кэш pip и Docker-слоёв

В `setup-python` включила кэш pip с ключом по `app/requirements-dev.txt`. Сборку перевела на Buildx и `docker/build-push-action@v6`. Для сканирования образ загружался в Docker раннера через `load: true`. Публикация оставалась отдельным шагом с `push: true` после сканирования.

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
    cache-dependency-path: app/requirements-dev.txt

- uses: docker/setup-buildx-action@v3

- name: Build image
  uses: docker/build-push-action@v6
  with:
    context: app
    load: true
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

| Прогон | Задача `docker` | Шаг `Build image` |
|---|---:|---:|
| До добавления кэша | 40 с | 11 с |
| Первый прогон с новым кэшем, № 9 | 56 с | 15 с |
| Повторный прогон, № 10 | 49 с | 9 с |

На повторном прогоне Buildx переиспользовал неизменившиеся слои, и шаг сборки сократился с 15 до 9 секунд. Задача `docker` сократилась с 56 до 49 секунд относительно первого прогона с кэшем. Общая длительность workflow составила 1:19 и 1:20 соответственно. [До кэша](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50639800007/job/156257294074) · [Первый прогон](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50644835158/job/156273049804) · [Повторный прогон](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50645211276/job/156274251718)

![Настройка кэша pip](отчет/png/l2-01-pip-cache.png)

![Два прогона после добавления кэша](отчет/png/l2-01-cache-runs.png)

*Рис. 6–7. Настройки pip-кэша и общая длительность двух прогонов. Для скриншотов времени именно задачи `docker` открыть задачи № 9 и № 10 по ссылкам выше.*

### Задание 2. Версия из Git-тега

Добавила запуск CI по тегам `v*` и подключила `docker/metadata-action@v5`. Тег `v0.1.0` дал образ `0.1.0` и `sha-998d983`. В релизном образе `APP_VERSION` получил значение `0.1.0`. По явному правилу задания `latest` обновлялся только из `main`. В последующих заданиях SHA-тег расширила до полного SHA.

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
```

```yaml
- name: Docker metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/pnchtlooo/pipeline-lab
    flavor: latest=false
    tags: |
      type=sha
      type=semver,pattern={{version}}
      type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

![GHCR с тегами 0.1.0 и sha-998d983](отчет/png/l2-02-ghcr-tags.png)

![Ответ приложения с версией 0.1.0](отчет/png/l2-02-version.png)

*Рис. 8–9. Релизные теги в GHCR и результат деплоя через Artifactory.*

### Задание 3. Находки HIGH и выбор исправления

Расширила сканирование до `CRITICAL,HIGH`. Большинство находок не имело доступной исправленной версии для текущего набора пакетов образа. Обычное обновление пакетов не могло устранить эти находки, пока исправления не появятся у поставщика. После включения `ignore-unfixed: true` осталась одна находка с доступным исправлением. [Исходный лог Trivy](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50646439865/job/156278171524) · [Лог после ignore-unfixed](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50647059708/job/156280027263)

| CVE | Пакет | Установленная версия | Исправленная версия | Уровень |
|---|---|---|---|---|
| CVE-2025-47273 | setuptools | 70.3.0 | 78.1.1 | HIGH |

Обновление отдельно установленного `setuptools` не устранило находку: версия `70.3.0` оставалась указана в метаданных зависимостей самого `pip`. В итоговом Dockerfile `pip` устанавливает зависимости и затем удаляется. Flask при запуске его не использует. После этой правки сканирование прошло с `CRITICAL,HIGH`. Исключение для CVE не добавляла. [Прогон после первой попытки исправления](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50647738472)

```dockerfile
RUN python -m pip install --no-cache-dir -r requirements.txt \
    && python -m pip uninstall -y pip
```

Дополнительные скриншоты для задания: таблица оставшейся находки и зелёный прогон после удаления `pip`. Отдельных снимков этого задания в материалах нет.

### Задание 4. Исправление сломанного workflow

| Ошибка | Исправление |
|---|---|
| `Invalid workflow file` | Выровняла отступ `ruff check app` с остальными шагами YAML. |
| `repository name must be lowercase` | Заменила `DEMO-APP` на `demo-app`. |
| `unauthorized` на `Push image` | Добавила вход в GHCR с `GITHUB_TOKEN` перед публикацией. |

После трёх отдельных исправлений обе задачи прошли, а образ `ghcr.io/pnchtlooo/demo-app` был опубликован. Затем удалила `.github/workflows/broken.yml` отдельным коммитом.

![История broken.yml с зелёным итоговым прогоном](отчет/png/l2-04-broken-workflow.png)

*Рис. 10. История запусков учебного workflow с итоговым зелёным запуском № 4.*

### Задание 5. Smoke-тест в пайплайне

Добавила задачу `smoke`, которая зависит от `docker`, входит в GHCR, скачивает только что опубликованный образ и запускает его на порту 8000. Проверка ждёт `/health` с повторными попытками и сверяет версию ответа `/` с ожидаемой. В итоговом workflow образ выбирается по digest шага публикации, чтобы проверять образ именно своего прогона.

```yaml
- name: Pull and run the published image
  env:
    IMAGE: ghcr.io/pnchtlooo/pipeline-lab@${{ needs.docker.outputs.image-digest }}
  run: |
    docker pull "$IMAGE"
    docker run -d --name smoke-app -p 8000:8000 "$IMAGE"

- name: Check health and version
  shell: bash
  env:
    EXPECTED_VERSION: ${{ needs.docker.outputs.app-version }}
  run: |
    curl --fail --silent --show-error --retry 10 --retry-all-errors \
      --retry-delay 1 --max-time 5 http://localhost:8000/health |
      tee /dev/stderr | jq -e '.status == "ok"' >/dev/null
    curl --fail --silent --show-error http://localhost:8000/ |
      jq -e --arg version "$EXPECTED_VERSION" '.version == $version'
```

Для отрицательной проверки временно выставила `/health` статус 500, сохранив JSON. `lint-test` и `docker` прошли, а `smoke` упал на HTTP 500. После возврата статуса 200 пайплайн прошёл целиком. [Финальный зелёный прогон](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50656098523)

![Smoke падает на HTTP 500](отчет/png/l2-05-smoke-red.png)

![Зелёный прогон после возврата HTTP 200](отчет/png/l2-05-smoke-green.png)

*Рис. 11–12. Отрицательная проверка и контрольный зелёный прогон.*

### Задание 6. Продвижение из staging в release

Создала локальные Docker-репозитории `docker-staging-local` и `docker-release-local`. Скачала образ через виртуальный репозиторий, отправила его в staging с тегом `0.1.1` и скопировала в release.

```bash
jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=0.1.1 --copy=true --server-id=pipeline-lab
```

```text
Promoted image pipeline-lab to: docker-release-local repository.
Found 1 artifact.
docker-release-local/pipeline-lab/0.1.1/list.manifest.json
```

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.1.1
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

Promotion позволяет проверить образ в staging, затем скопировать в release тот же артефакт без пересборки. `--source-tag` ограничивает операцию выбранным тегом, а `--copy=true` сохраняет образ в staging. После деплоя из release `/health` вернул `{"status":"ok"}`.

![Поиск манифеста 0.1.1 в release](отчет/png/l2-06-release-search.png)

*Рис. 13. Список артефактов release. Вывод promotion приведён текстом выше.*

### Задание 7. Откат на предыдущую версию

Добавила поле `message` в ответ `/`, выпустила `v0.1.2`, продвинула образ в release и задеплоила его. Для отката вернула в Compose тег `0.1.1` и запустила готовый образ:

```bash
docker compose -f docker-compose.deploy.yml up -d --no-build --pull always
curl -fsS http://localhost:8080/
```

```text
До:    {"message":"Hello from pipeline-lab!","service":"demo-app","version":"0.1.2"}
После: {"service":"demo-app","version":"dcb13c3b96d1c9c8c94ee54142c3c882607f1c03"}
```

SHA после отката — встроенный `APP_VERSION` предыдущего образа, сохранённого в release под тегом `0.1.1`.

1. Откат занял **11,65 секунды** от смены тега до подтверждённого ответа. Переключение контейнера на новую версию само по себе заняло около 10,4 секунды, но полный выпуск дополнительно включал CI, публикацию и promotion. Полное время выпуска отдельно не замерялось.
2. При сборке на сервере для отката пришлось бы восстановить старый код и зависимости и повторить сборку. Это увеличило бы время и могло бы дать другой артефакт при изменившихся зависимостях.
3. `latest` меняет указатель при публикации. Семвер-тег или SHA-тег позволяет выбрать известную версию, если теги не перезаписываются. Digest однозначно идентифицирует содержимое образа.

![Ответ до отката с версией 0.1.2](отчет/png/l2-07-before-rollback.png)

![Команды и ответ после возврата к образу 0.1.1](отчет/png/l2-07-after-rollback.png)

*Рис. 14–15. Ответы приложения до и после отката.*

### Задание 8. Полный цикл с нуля

Проверила зелёный `main`, выпустила `v1.0.0` и `v1.0.1`. Для обеих версий проверила публикацию в GHCR, появление манифеста в кэше Artifactory и promotion через `docker-staging-local` в `docker-release-local`. Обе версии задеплоила из release.

Во время выпуска `1.0.0` исправила гонку между прогонами `main` и релизного тега: оба могли публиковать разные образы под одним SHA-тегом. Smoke-тест теперь использует digest, полученный в своём прогоне. [Зелёный main](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50662640753) · [Зелёный v1.0.0](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50661846792) · [Зелёный v1.0.1](https://github.com/pnchtlooo/pipeline-lab/actions/runs/50663026612)

| Проверка | До отката | После отката |
|---|---|---|
| `curl http://localhost:8080/` | `"version":"1.0.1"` | `"version":"1.0.0"` |
| `curl http://localhost:8080/health` | `{"status":"ok"}` | `{"status":"ok"}` |
| Образ в release | `docker-release-local/pipeline-lab:1.0.1` | `docker-release-local/pipeline-lab:1.0.0` |

Откат занял **11,48 секунды** от переключения тега до подтверждённого ответа `1.0.0`. Контейнер остался в статусе `Up`. Пересборка не потребовалась.

![Ответы приложения после деплоя 1.0.0](отчет/png/l2-08-release-100.png)

*Рис. 16. Версия `1.0.0` и успешный health-check.*

#### Зачётный чек-лист

| Пункт | Результат и скриншот для сдачи |
|---|---|
| Удалён `broken.yml` | В `.github/workflows` остался `ci.yml`. Для скриншота открыть каталог в `main`. |
| `.trivyignore` с комментарием | В файле описано исправление CVE через удаление `pip`. Список исключений пуст. Для скриншота открыть файл в GitHub. |
| Зелёные прогоны ветки и тега | Ссылки на зелёные прогоны приведены выше. Для скриншота открыть Actions с зелёными запусками `main` и релизного тега. |
| Compose указывает на release | В `docker-compose.deploy.yml` указан `localhost:8081/docker-release-local/pipeline-lab:1.0.0`. Для скриншота показать строку `image` и `docker compose -f docker-compose.deploy.yml ps`. |
| Откат к `1.0.0` быстрее минуты | Зафиксировано 11,48 с. Для скриншота нужен терминальный вывод обеих версий и строка `Rollback through verified response: 11.48 s`. Имеющийся снимок показывает ответ `1.0.0`. |

Для живого показа преподавателю подготовлены зелёный прогон `v1.0.1`, образ в release и подтверждённые ответы приложения до и после отката.

**Итог:** пайплайн проверяет код, собирает и сканирует образ, публикует его и проверяет запуск. Образы проходят через staging в release. Проверены два отката на готовые образы — за **11,65 с** в задании 7 и **11,48 с** в зачётном задании.
