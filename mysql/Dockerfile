FROM mysql:8.4.13.1

LABEL maintainer="hyancat.cn@gmail.com"

# Write Permission
RUN usermod -u 1000 mysql && chown mysql.mysql /var/run/mysqld/

ENV MYSQL_PORT 3306
EXPOSE $MYSQL_PORT
