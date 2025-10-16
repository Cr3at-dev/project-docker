# Multi-stage build для backend
FROM node:18-alpine AS deps

# Установка зависимостей для node-gyp
RUN apk add --no-cache python3 make g++

WORKDIR /app

# Копируем package files
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# Stage для сборки (если нужно)
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
COPY . .

# Stage финальный
FROM node:18-alpine AS runner

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001

WORKDIR /app

# Копируем зависимости и приложение
COPY --from=deps --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app ./

# Создаем директорию для логов и даем права
RUN mkdir -p /app/logs && chown -R nodejs:nodejs /app/logs

USER nodejs

EXPOSE 3001

# Используем переменные окружения для конфигурации
ENV NODE_ENV=production
ENV PORT=3001

CMD ["node", "server.js"]

