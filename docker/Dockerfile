FROM ghcr.io/kanisterio/kanister-tools:0.114.0
RUN curl -L -o /usr/local/bin/jq https://github.com/stedolan/jq/releases/download/jq-1.6/jq-linux64 \
    && chmod +x /usr/local/bin/jq
COPY --from=mysql:8.0 /usr/bin/mysqldump /usr/local/bin/mysqldump
COPY --from=mysql:8.0 /usr/bin/mysql /usr/local/bin/mysql
RUN chmod +x /usr/local/bin/mysqldump
