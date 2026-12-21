**Занятие 1 — собираем пайплайн вместе с преподавателем**

**Шаг 0. Подготовка**

<img width="1505" height="842" alt="image" src="https://github.com/user-attachments/assets/5e09afe6-ed0a-4272-9a78-3b40f014d8b6" />

**Шаг 1. Локальный прогон — то, что CI будет делать за нас**

Локальный запуск позволяет обнаружить и исправить ошибки в коде до отправки изменений в репозиторий. Это сокращает количество неуспешных запусков CI, экономит время разработчика и вычислительные ресурсы. CI обеспечивает автоматическую и воспроизводимую проверку кода в едином окружении независимо от локальных настроек разработчика. Локальные проверки CI дополняют друг друга, повышая качество и надёжность разработки.

**Шаг 2. Первый workflow: lint + test**

<img width="1495" height="837" alt="image" src="https://github.com/user-attachments/assets/7377eadd-dc20-4c5d-a9b1-20f0b7c5921b" />

**Шаг 3. Собираем Docker-образ в CI**

<img width="595" height="506" alt="image" src="https://github.com/user-attachments/assets/084c8eae-3038-4972-a716-1570f226e3c1" />

**Шаг 4. Trivy: сканируем образ и чиним**

Упавший прогон

<img width="1495" height="844" alt="image" src="https://github.com/user-attachments/assets/7261ed09-e3ac-4c52-8adf-b99a08280cef" />

Зелёный прогон после починки

<img width="1502" height="848" alt="image" src="https://github.com/user-attachments/assets/1b364a0c-abdb-419a-a259-6c9f6ccca2a9" />

**Шаг 5. Публикуем образ в GHCR**

Страница пакета в GHCR с двумя тегами

<img width="1508" height="663" alt="image" src="https://github.com/user-attachments/assets/808a0040-7478-46cf-bd18-71a921acfd43" />

**Шаг 6. Artifactory перед деплоем: единая точка входа**

Кэширование Docker-образа в удалённом репозитории Artifactory

<img width="1503" height="848" alt="image" src="https://github.com/user-attachments/assets/a9c78307-cfeb-4f4e-b112-b335200aa207" />

**Шаг 7. Деплой**

<img width="603" height="142" alt="image" src="https://github.com/user-attachments/assets/c05dfed4-78bb-4491-8a8d-54608aa8cc2e" />
