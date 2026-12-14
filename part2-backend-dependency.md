# Part 2: Подключение Maven-зависимости и запуск Backend-приложения

## Цель задания
Подключить опубликованный в первой части пакет (`org.artifactory:firstpack:1.6`) в Java Spring Boot проект (`com.softserve:crud`), собрать исполняемый `.jar`-файл, запустить веб-сервер и проверить работу эндпоинта сортировки товаров по цене.

---

## Пошаговое выполнение

### Шаг 1. Подготовка репозитория Backend
1. Скачан и распакован проект **Backend** (`com.softserve:crud:0.0.1-SNAPSHOT`).
2. Исходный код загружен в отдельный репозиторий на GitHub (`mas-ua/artifact-backend`).

### Шаг 2. Настройка `pom.xml` в проекте Backend
В файл `pom.xml` добавлены два блока:
1. В секцию `<repositories>` добавлен адрес реестра GitHub Packages (на одном уровне с существующими репозиториями Spring, без вложенных тегов `<repositories>`):

```xml
<repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
    <repository>
        <id>spring-snapshots</id>
        <name>Spring Snapshots</name>
        <url>https://repo.spring.io/snapshot</url>
        <releases>
            <enabled>false</enabled>
        </releases>
    </repository>
    <repository>
        <id>github</id>
        <url>https://maven.pkg.github.com/mas-ua/artifactory</url>
    </repository>
</repositories>
```

2. В секцию `<dependencies>` добавлена зависимость на созданный ранее артефакт:

```xml
<dependency>
    <groupId>org.artifactory</groupId>
    <artifactId>firstpack</artifactId>
    <version>1.6</version>
</dependency>
```

### Шаг 3. Сборка проекта через GitHub Actions
1. В репозитории создан файл `.github/workflows/build.yml` (исправлены опечатки в пути папки `github/workflows` и `.github/workflow` на корректный `.github/workflows/build.yml`).
2. Workflow автоматически формирует `settings.xml` с правами `packages: read`, скачивает зависимость из GitHub Packages, собирает приложение командой `mvn clean package -s settings.xml` и загружает итоговый файл `crud-0.0.1-SNAPSHOT.jar` в артефакты сборки (`backend-jar`):

```yaml
name: Build Backend

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read
  packages: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Create settings.xml
        run: |
          cat <<EOF > settings.xml
          <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
                    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                                        https://maven.apache.org/xsd/settings-1.0.0.xsd">
            <servers>
              <server>
                <id>github</id>
                <username>${{ github.actor }}</username>
                <password>${{ secrets.GITHUB_TOKEN }}</password>
              </server>
            </servers>
          </settings>
          EOF
      - name: Build with Maven
        run: mvn clean package -s settings.xml
      - name: Upload JAR artifact
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar
          path: target/*.jar
```

### Шаг 4. Локальный запуск сервера на Windows
1. Скачан и распакован собранный артефакт `backend-jar.zip` с файлом `crud-0.0.1-SNAPSHOT.jar`.
2. Установлена среда выполнения Java 17 через менеджер пакетов Windows:
   ```cmd
   winget install EclipseAdoptium.Temurin.17.JRE
   ```
3. После перезапуска терминала запущен Spring Boot сервер на порту `8080`:
   ```cmd
   java -jar crud-0.0.1-SNAPSHOT.jar --server.port=8080
   ```

### Шаг 5. Проверка работы в браузере
1. В браузере открыт адрес `http://localhost:8080/products?sort=byPrice`.
2. Приложение успешно обработало запрос с использованием классов из подключенной зависимости и вернуло JSON-список товаров, отсортированный по возрастанию цены (`Salt` — 19.00, `Bread` — 20.00, `Sugar` — 32.00, `Milk` — 32.00, `Butter` — 62.00).
3. Сделаны подтверждающие скриншоты запущенного терминала и ответа в браузере.
