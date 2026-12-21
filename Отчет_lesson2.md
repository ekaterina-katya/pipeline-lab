**Lesson2**

**Задание 1. Кэшируем зависимости и слои**

Первый прогон пайплайна с формированием кэша Docker-слоeв

<img width="1494" height="844" alt="image" src="https://github.com/user-attachments/assets/81bcd145-0c53-44db-8865-2aff261bdd50" />

Второй прогон пайплайна после формирования кэша Docker-слоев

<img width="1498" height="648" alt="Снимок экрана — 2026-12-21 в 21 01 03" src="https://github.com/user-attachments/assets/be4e3cfc-4e17-4761-943f-44e894ed2191" />

Успешное восстановление кэша pip-зависимостей при повторном запуске пайплайна

<img width="1496" height="844" alt="image" src="https://github.com/user-attachments/assets/51a918a0-bb4a-4b40-b42d-fe9c8153e24a" />

Второй прогон выполняется быстрее первого благодаря повторному использованию сохранённых pip-зависимостей и Docker-слоев, что позволяет сократить время установки зависимостей и сборки образа.

**Фрагменты ci.yml с настройками кэша.**

Для pip:

cache: pip

cache-dependency-path: app/requirements-dev.txt

Для Docker:

cache-from: type=gha

cache-to: type=gha,mode=max

Показатель	До кэширования	Первый прогон	Второй прогон
Джоба docker	33 с	55 с	46 с
Build image	12 с	21 с	7 с

**Задание 2. Версия из git-тега**

Автоматическое формирование тегов Docker-образа на основе релизного Git-тега v0.1.0

<img width="1503" height="850" alt="image" src="https://github.com/user-attachments/assets/c61913ee-46e4-4e3b-b99a-bd0790f629d9" />

Опубликованный Docker-образ версии 0.1.0 и его теги в GitHub Container Registry

<img width="1501" height="828" alt="image" src="https://github.com/user-attachments/assets/77a241a2-f63f-436c-805b-aff438629931" />

<img width="600" height="187" alt="image" src="https://github.com/user-attachments/assets/36a5f593-8a43-4359-b7a7-ba1d32954dcf" />

Реализовано автоматическое версионирование Docker-образов на основе Git-тегов. После отправки тега v0.1.0 образ успешно опубликован в GHCR, скачан через Artifactory и развёрнут с помощью Docker Compose. Проверка приложения подтвердила соответствие его версии релизному тегу.

**Фрагмент workflow с metadata-action**

- name: Docker metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/ekaterina-katya/pipeline-lab
    flavor: |
      latest=auto
    tags: |
      type=sha
      type=semver,pattern={{version}}
      type=raw,value=latest,enable={{is_default_branch}}

  **Задание 3. HIGH-находки и осознанный .trivyignore**

  
Результаты сканирования Docker-образа с уровнями критичности CRITICAL и HIGH

<img width="1498" height="837" alt="image" src="https://github.com/user-attachments/assets/c4b42492-2781-4e61-bc5d-4cf583106343" />

Результаты сканирования Docker-образа до фильтрации уязвимостей без доступных исправлений

<img width="1493" height="839" alt="image" src="https://github.com/user-attachments/assets/94ee374e-1463-4802-a875-f1dbffc28143" />

Большинство обнаруженных уязвимостей относится к системным пакетам Debian, входящим в состав базового Docker-образа. Для части таких уязвимостей исправленные версии пакетов могут быть ещё недоступны. В этом случае устранение уязвимостей стандартным обновлением пакетов невозможно до выпуска соответствующих исправлений разработчиками.

Результаты сканирования Trivy после добавления параметра ignore-unfixed

<img width="1485" height="843" alt="image" src="https://github.com/user-attachments/assets/0212e9d2-cbcf-4429-9891-4042c746d64d" />

Большинство обнаруженных уязвимостей относится к системным пакетам Debian, входящим в состав базового Docker-образа. Для 51 из 52 обнаруженных уязвимостей исправления в используемых пакетах недоступны, что подтверждается результатами повторного сканирования с параметром ignore-unfixed. Устранить такие уязвимости стандартным обновлением пакетов невозможно до выпуска соответствующих исправлений.

Итоговые параметры Trivy:

severity: 'CRITICAL,HIGH'
ignore-unfixed: true
trivyignores: .trivyignore
exit-code: "1"

Успешное выполнение CI/CD-пайплайна после настройки исключения CVE-2025-47273

<img width="1496" height="847" alt="image" src="https://github.com/user-attachments/assets/dfe424a0-ee64-498a-bf3e-37ba8732a9bd" />

Результаты сканирования Trivy после обновления setuptools и настройки исключения CVE-2025-47273

<img width="1495" height="846" alt="image" src="https://github.com/user-attachments/assets/634b31b6-153a-433f-bbc4-0b87f6dc750b" />

В ходе выполнения задания настроено сканирование уязвимостей уровней HIGH и CRITICAL, реализована фильтрация находок без доступных исправлений и документировано исключение для CVE-2025-47273. CI/CD-пайплайн успешно завершён. Проверка безопасности остаётся обязательным этапом перед публикацией Docker-образа в GHCR.

**Задание 4. Почините сломанный пайплайн**

**Ошибка 1**

Нарушение структуры YAML из-за неправильного отступа перед командой ruff check app → исправлен отступ, восстановлена корректная структура списка шагов workflow.

**Ошибка 2**

Использование заглавных букв в имени Docker-образа DEMO-APP → имя заменено на demo-app в нижнем регистре.

**Ошибка 3**

403 Forbidden — failed to fetch anonymous token.

Сборка образа и сканирование Trivy прошли успешно. Проблема только в отсутствии авторизации в GHCR.

Ошибки исправлены

<img width="1481" height="842" alt="image" src="https://github.com/user-attachments/assets/084ed42f-98ea-46f9-b60e-e13e04434810" />

**Задание 5. Smoke-тест в пайплайне**

Фрагмент workflow с джобой smoke

<img width="1499" height="817" alt="image" src="https://github.com/user-attachments/assets/420e5c20-7f31-4582-863e-e3c5dd311c80" />

Упавший прогон со сломанным health-эндпоинтом

<img width="1496" height="850" alt="image" src="https://github.com/user-attachments/assets/6aa8a256-c277-4e4f-b811-a5192cf93089" />

Финальный зелёный прогон

<img width="1495" height="836" alt="image" src="https://github.com/user-attachments/assets/c30cc2c6-2f50-47d4-b073-089ae124f144" />

**Задание 6. Promotion: staging → release**

Результат продвижения Docker-образа из staging в release и проверка содержимого целевого репозитория

<img width="755" height="306" alt="Unknown" src="https://github.com/user-attachments/assets/334f8ab2-c91e-4744-bad8-98e9de25d527" />

Список файлов release-репозитория после promotion

<img width="752" height="450" alt="image" src="https://github.com/user-attachments/assets/8e36ac4e-2aad-4b7b-889e-476958f27108" />

Развёртывание приложения из release-репозитория и проверка его работоспособности

<img width="754" height="352" alt="image" src="https://github.com/user-attachments/assets/4a54eda8-5efc-42a6-a117-655108630f3b" />

Обновлённый docker-compose.deploy.yml

services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.2.0
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped

    Promotion позволяет разделить этапы проверки и публикации Docker-образа. Сначала образ размещается в staging-репозитории, а после прохождения необходимых проверок переносится или копируется в release без повторной сборки. Такой подход обеспечивает контроль качества, сохранение целостности артефакта и снижение риска развёртывания непроверенных образов в продуктивной среде.

**Задание 7. Откат на предыдущую версию**

Развертывание новой версии приложения 0.3.1 до выполнения отката

<img width="753" height="126" alt="image" src="https://github.com/user-attachments/assets/7cfa1f44-413c-43d7-b96f-b9e01cbdef25" />

Откат приложения на предыдущую версию 0.2.0

<img width="755" height="340" alt="image" src="https://github.com/user-attachments/assets/d971733e-db0c-4161-8631-3b911e9ed44e" />

Команды отката

sed -i '' 's/pipeline-lab:0.3.1/pipeline-lab:0.2.0/' docker-compose.deploy.yml

docker compose -f docker-compose.deploy.yml pull
docker compose -f docker-compose.deploy.yml up -d

curl -fsS --retry 10 --retry-delay 2 --retry-all-errors --max-time 5 http://localhost:8080/health
curl -fsS http://localhost:8080/

1. Сколько времени занял откат по сравнению с выпуском новой версии?

Выпуск новой версии занял 507 секунд, а откат — 7 секунд. Таким образом, откат оказался в 72,4 раза быстрее, поскольку не потребовал повторной сборки, тестирования и публикации образа. При этом время выпуска включало исправление ошибки smoke-теста.

2. Что было бы, если бы образы не хранились в реестре, а собирались на сервере при деплое?

Для отката потребовалось бы восстановить предыдущую версию исходного кода и повторно собрать образ. Это увеличило бы время восстановления приложения и создало риск получения отличающейся сборки из-за изменения зависимостей.

3. Почему тег latest для отката не подходит, а тег-хэш или семвер — подходит?

