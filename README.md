# Домашнее задание к занятию "`Репликация и масштабирование. Часть 1`" - `Сухотин Григорий`

---

### Задание 1

У репликации master-slave имеется один главный сервер (master) и один и несколько подчиненных (slave). Запись осуществляется только через master. Для чтения используется slave

У репликации master-master все сервера являются одновременно и master, и slave для других, то есть в отличии от master-slave запросы на запись и чтение можно направлять на любой из серверов

### Задание 2

Dockerfile_master
```
FROM mysql:9.3
# Копируем файлы конфигурации
COPY ./master.cnf /etc/mysql/conf.d/my.cnf
COPY ./master.sql /docker-entrypoint-initdb.d/start.sql
# Переменные окружения для настройки репликации
ENV MYSQL_ROOT_PASSWORD=12345
# Запускаем сервисы
CMD ["mysqld"]
```

Dockerfile_slave
```
FROM mysql:9.3
# Копируем файлы конфигурации
COPY ./slave.cnf /etc/mysql/conf.d/my.cnf
COPY ./slave.sql /docker-entrypoint-initdb.d/start.sql
# Переменные окружения для настройки репликации
ENV MYSQL_ROOT_PASSWORD=12345
# Запускаем сервисы
CMD ["mysqld"]
```

master.cnf
```
[mysqld]
server-id=1
log-bin = mysql-bin
binlog_format=ROW
```

slave.cnf
```
[mysqld]
server-id=2
read_only = 1
```

master.sql
```
CREATE USER 'repl'@'%' IDENTIFIED BY 'slavepass'; -- создаём пользователя для реплики
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%'; -- выдаём права для репликации новому пользователю
FLUSH PRIVILEGES; -- принудительно применяем изменения
```

slave.sql
```
CHANGE REPLICATION SOURCE TO -- изменяем источник полученяи данных журнала в версиях
до MySQL 8.0.23 ( CHANGE MASTER TO)
SOURCE_HOST='mysql_master', -- хост мастера
SOURCE_USER='repl', -- пользователь для репликации
SOURCE_PASSWORD='slavepass', -- пароль пользователя для репликации
SOURCE_SSL=1; -- включаем ssl
START REPLICA; -- запускаем реплику
```

Сборка:
```
docker build -t pg_master -f ./Dockerfile_master .
docker build -t pg_slave -f ./Dockerfile_slave . 
```

![Сборка master](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-1.png)
![Сборка slave](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-2.png)

Добавление сети:
```
docker network create replication
```

![Добавление сети](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-3.png)

Запуск контейнеров:
```
docker run --name mysql_master --net replication -p 3306:3306 mysql_master
docker run --name mysql_slave --net replication -p 3307:3306 mysql_slave
```

![Запуск master](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-4.png)
![Запуск slave](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-5.png)

Заполнение БД на master:
```
CREATE database world;
SHOW databases;
USE world;
CREATE table city (Name varchar(30), CountryCode varchar(30), District varchar(30), Population int);
INSERT INTO city (Name, CountryCode, District, Population) VALUES
('Test-Replication', 'ALB', 'Test', 42);
```

![Заполнение БД на master](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-6.png)

Чтение из БД на slave:
```
SHOW databases;
USE world;
SHOW tables;
SELECT * FROM city;
```

![Вывод списков БД](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-7.png)
![Вывод таблиц](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-8.png)
![Выборка из таблицы](https://github.com/grigarazh/12-01-hw/blob/12-06-hw/img/hw-12-06-9.png)