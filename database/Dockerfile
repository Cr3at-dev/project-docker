FROM postgres:15-alpine

# Копируем скрипты инициализации
COPY init.sql /docker-entrypoint-initdb.d/

# Даем права на выполнение
RUN chmod 0666 /docker-entrypoint-initdb.d/init.sql

# Настройка прав
RUN chown -R postgres:postgres /docker-entrypoint-initdb.d/

EXPOSE 5432
