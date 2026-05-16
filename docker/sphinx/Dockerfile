FROM ubuntu:20.04

# Устанавливаем Sphinx из репозитория
RUN apt-get update && \
    apt-get install -y sphinxsearch

# Копируем конфигурационный файл
COPY ./docker/sphinx/sphinx.conf /etc/sphinxsearch/sphinx.conf

# Настраиваем порты
EXPOSE 9312 9306

# Запускаем Sphinx
CMD ["searchd", "--nodetach"]