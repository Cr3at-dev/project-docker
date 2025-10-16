# Multi-stage build для frontend
FROM node:18-alpine AS deps

WORKDIR /app

# Копируем package files
COPY package*.json ./
RUN npm ci

# Stage для сборки
FROM node:18-alpine AS builder

WORKDIR /app
COPY . .
COPY --from=deps /app/node_modules ./node_modules

# Собираем приложение
RUN npm run build

# Stage финальный - nginx для статики
FROM nginx:alpine AS runner

# Копируем собранное приложение
COPY --from=builder /app/build /usr/share/nginx/html

# Копируем конфиг nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
