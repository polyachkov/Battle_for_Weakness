FROM ubuntu:latest
LABEL authors="Zimbel"

# --- Этап 1: Сборка фронтенда ---
FROM node:20 AS build

WORKDIR /app

# Скопировать package.json и package-lock.json
COPY package*.json ./

# Установить зависимости
RUN npm ci

# Скопировать остальной код и собрать проект
COPY . .
RUN npm run build -- --configuration production

# --- Этап 2: Nginx для отдачи собранного фронта ---
FROM nginx:stable-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/first-angular/ /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
