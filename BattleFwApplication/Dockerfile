FROM ubuntu:latest
LABEL authors="Zimbel"

# ---------- Этап сборки ----------
FROM gradle:8.7-jdk21 AS builder
WORKDIR /app

# Копируем всё в контейнер (Gradle сам возьмёт build.gradle и settings.gradle)
COPY . .

# Собираем jar без тестов
RUN gradle clean bootJar -x test

# ---------- Этап запуска ----------
FROM eclipse-temurin:21-jre
WORKDIR /app

# Копируем jar из предыдущего этапа
COPY --from=builder /app/build/libs/*.jar app.jar

# Переменные окружения (лучше переопределять через docker-compose)
ENV SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/battlefw
ENV SPRING_DATASOURCE_USERNAME=bfw
ENV SPRING_DATASOURCE_PASSWORD=BFWNSU
ENV SPRING_PROFILES_ACTIVE=prod

ENTRYPOINT ["java", "-jar", "app.jar"]