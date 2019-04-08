# Содержание

* [Разработка структуры БД](#Разработка-структуры-БД)
    * [Информационная система авиакомпании](#Информационная-система-авиакомпании)
* [Язык SQL-DDL](#Язык-sql-ddl)
    * [Скрипт БД для создания схемы](#Скрипт-БД-для-создания-схемы)
    * [Скрипт, заполняющий все таблицы БД данными](#Скрипт-заполняющий-все-таблицы-БД-данными)
    * [Выполнение SQL-запросов, изменяющих схему созданной БД](#Выполнение-sql-запросов-изменяющих-схему-созданной-БД)
* [Генерация тестовых данных](#Генерация-тестовых-данных)
    * [Исправление ошибок](#Исправление-ошибок)
    * [Сбор данных, используемых генератором](#Сбор-данных-используемых-генератором)
    * [Написание параметризированного генератора](#Написание-параметризированного-генератора)
    * [Генерация тестовых данных](#Генерация-тестовых-данных)
* [Язык SQL-DML](#Язык-sql-dml)
    * [Выполнение стандартных запросов](#Выполнение-стандартных-запросов)
    * [Индивидуальное задание](#Индивидуальное-задание)
    * [Сохранение запросов в БД](#Сохранение-запросов-в-БД)
* [SQL-программирование: ХП и триггеры](#sql-программирование-ХП-и-триггеры)
    * [Задача 1](#Задача-1)
    * [Задача 2](#Задача-2)
* [Выводы](#Выводы)

# Разработка структуры БД

## Информационная система авиакомпании

Администрация авиакомпании "Эхо-Авиа" в год экологии решила отказаться от бумажного ведения журналов клиентов и ручного составления расписания полетов в пользу информационной системы.

Авиакомпания пользуется услугами местного аэропорта "Бумеранг" для размещения самолетов. Самолеты отличаются по имени, числу пассажирских мест, крейсерской скорости (в км/ч) и имеют свой срок службы. Каждый самолет строится один раз, а в один и тот же год может быть построено несколько бортов.

Любым самолетом будет управлять один из пилотов, имеющий рейтинг, выраженный числовым значением, и зарабатывающий соответствующую зарплату за каждый час налета. Компании важно знать имя и возраст пилота (по дню рождения).

Все рейсы "Эхо-Авиа" следуют из "Бумеранга" до одного из аэропортов, с которыми имеется авиасообщение. Такие аэропорты расположены на известном расстоянии от "Бумеранга" в километрах. Кроме названия, страны и города аэропорта, пилотам нужно знать географические координаты. После прибытия производится посадка новых пассажиров на борт "Эхо-Авиа" и самолет возвращается обратно. Рейсы совершаются в заданное время по UTC+0, c назначенным пилотом на одном из бортов компании. Продолжительность полета зависит от магистральной скорости самолета и расстояния между аэропортами.

Пассажиры при покупке билетов на рейс указывают свое имя, дату рождения и номер телефона, который у всех разный. Билет покупается только в одно направление по некоторой цене в рублях, при этом указывается место посадки и фиксируется дата приобретения.

ER-диаграмма информационной системы:

![ER-диаграмма информационной системы](https://user-images.githubusercontent.com/10958284/55727975-b2efb880-5a02-11e9-9a04-3be97753e4e5.png "ER-диаграмма информационной системы")

# Язык SQL-DDL

#### Задание

1. Создание скрипта БД в соответствии с согласованной схемой (должны присутствовать первичные и внешние ключи, ограничения на диапазоны значений). Продемонстрировать скрипт преподавателю.
2. Создание скрипта, заполняющий все таблицы БД данными
3. Выполнение SQL-запросов, изменяющих схему созданной БД "по заданию преподавателя". Продемонстрировать их работу преподавателю.

## Скрипт БД для создания схемы

Скрипт `echo-avia.sql`, создающий приведенную выше схему:
```sql
CREATE TABLE "Rating" (
        "rating" numeric(1) PRIMARY KEY,
        "salary_per_hour" int NOT NULL,
    CHECK ("salary_per_hour" > 0)
) WITH (
  OIDS=FALSE
);

CREATE TABLE "Pilot" (
        "id" SERIAL PRIMARY KEY,
        "name" varchar(200) NOT NULL,
        "bday" DATE NOT NULL,
        "rating" numeric(1) REFERENCES "Rating"("rating"),
    UNIQUE ("name", "bday"),
    CHECK ("bday" >= '1970-01-01')
) WITH (
  OIDS=FALSE
);

CREATE TABLE "Plane" (
        "id" serial NOT NULL,
        "name" varchar(100) NOT NULL,
        "year" DATE NOT NULL,
        "service_life" int NOT NULL DEFAULT '20',
        "speed" int NOT NULL,
        "capacity" int NOT NULL,
        CONSTRAINT Plane_pk PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);

CREATE TABLE "Airport" (
        "id" SERIAL PRIMARY KEY,
        "name" varchar(100) NOT NULL,
        "city" varchar(100) NOT NULL,
        "country" varchar(100) NOT NULL,
        "lat" numeric(8,5) NOT NULL,
        "lon" numeric(8,5) NOT NULL,
        "distance" int NOT NULL,
    UNIQUE("lat", "lon"),
    CHECK("distance" > 0)
) WITH (
  OIDS=FALSE
);

CREATE TABLE "Client" (
        "id" SERIAL PRIMARY KEY,
        "name" varchar(200) NOT NULL,
        "bday" DATE NOT NULL,
        "phone" varchar(20) NOT NULL UNIQUE,
    UNIQUE ("name", "bday", "phone"),
    CHECK ("bday" >= '1910-01-01')
) WITH (
  OIDS=FALSE
);

CREATE TABLE "Flight" (
        "id" SERIAL PRIMARY KEY,
        "pilot_id" int REFERENCES "Pilot"("id"),
        "aiport_id" int REFERENCES "Airport"("id"),
        "plane_id" int REFERENCES "Plane"("id"),
        "flight_date" TIMESTAMP NOT NULL,
        "flight_duration" interval NOT NULL,
    UNIQUE ("plane_id", "flight_date"),
    UNIQUE ("pilot_id", "flight_date"),
    CHECK ("flight_date" >= '2017-10-01'::date),
    CHECK ("flight_duration" >= '30 min'::interval)
) WITH (
  OIDS=FALSE
);


CREATE TABLE "Ticket" (
        "id" SERIAL PRIMARY KEY,
        "client_id" int REFERENCES "Client"("id"),
        "flight_id" int REFERENCES "Flight"("id"),
        "seat" int NOT NULL,
        "purchase_date" DATE NOT NULL,
        "price" int NOT NULL,
    UNIQUE ("client_id", "flight_id", "seat"),
    CHECK ("price" > 0),
    CHECK ("purchase_date" >= '2017-10-01')
) WITH (
  OIDS=FALSE
);
```

## Скрипт, заполняющий все таблицы БД данными

Скрипт `insertion.sql` заполняет базу данных, созданную на предыдущем шаге. Данные технически корректны, но бессмысленны.
```sql
INSERT INTO "Rating" (rating, salary_per_hour) VALUES
(1, 1000),
(2, 900),
(3, 800);

INSERT INTO "Plane" (name, year, service_life, speed, capacity) values
('A-300', '1991-01-01', 30, 890, 345),
('A-300', '1992-01-01', 30, 890, 345),
('Boeing-747', '1995-01-01', 35, 900, 460),
('Boeing-777', '1994-01-01', 33, 905, 300),
('IL-96', '1991-01-01', 36, 870, 400),
('A-320', '1990-01-01', 31, 840, 330);

INSERT INTO "Airport" (name, city, country, lat, lon, distance) VALUES
('Aldan', 'Abakan', 'Russia', 53.717564, 91.429317, 100),
('Pulkovo', 'St Petersburg', 'Russia', 59.9342, 30.3350, 100),
('Vnukovo', 'Moscow', 'Russia', 55.755, 37.6172, 400),
('Domodedovo', 'Moscow', 'Russia', 55.675, 37.61452, 500),
('Vityazevo', 'Anapa', 'Russia', 44.8857, 37.31991, 1000),
('Chrabrovo', 'Kaliningrad', 'Russia', 54.7104, 20.45244, 2000);

INSERT INTO "Pilot" (name, bday, rating) VALUES
('Irina', '1980-03-20', 2),
('Igor', '1978-12-11', 3),
('Oleg', '1981-05-05', 1),
('Olga', '1985-04-04', 1),
('Alex', '1986-03-01', 2);

INSERT INTO "Client" (name, bday, phone) VALUES
('Ivan Ivanov', '1990-01-01', '3928479832'),
('Andrey Rublev', '1973-09-09', '2398423'),
('Tatiana Maslany', '1980-11-11', '32224224'),
('Nikolay Kalka', '1985-12-12', '12432223'),
('Ekaterina Makarova', '1943-12-12', '324228823'),
('Natasha Lyonne', '1960-11-11', '899398483'),
('Kirill Sarychev', '1920-04-09', '924834999');
INSERT INTO "Flight"
    (pilot_id, aiport_id, plane_id, flight_date, flight_duration) VALUES
(1, 1, 4, '2017-10-01', '60 min'),
(2, 3, 3, '2017-10-02', '2 hours'),
(3, 4, 3, '2017-10-03', '3 hours'),
(4, 5, 1, '2017-10-03', '1 hour'),
(5, 6, 2, '2017-10-03', '2 hours'),
(1, 1, 4, '2017-10-04', '60 min'),
(2, 3, 3, '2017-10-04', '2 hours'),
(3, 2, 5, '2017-10-04', '3 hours'),
(4, 5, 3, '2017-10-05', '1 hour'),
(5, 3, 6, '2017-10-05', '2 hours');

INSERT INTO "Ticket"
    (client_id, flight_id, seat, purchase_date, price) VALUES
(1, 1, 20, '2017-10-01', 200),
(1, 2, 12, '2017-10-20', 210),
(2, 1, 21, '2017-10-02', 200),
(3, 1, 22, '2017-10-19', 200),
(4, 1, 19, '2017-10-18', 200),
(5, 1, 18, '2017-10-19', 200),
(6, 1, 18, '2017-10-19', 200),
(7, 1, 17, '2017-10-19', 200),
(7, 3, 43, '2017-10-09', 300),
(6, 4, 50, '2017-10-10', 350),
(5, 5, 1, '2017-10-11', 250),
(4, 6, 2, '2017-10-28', 266),
(3, 7, 3, '2017-10-22', 199),
(2, 8, 4, '2017-10-22', 199),
(1, 9, 5, '2017-10-17', 210),
(5, 10, 6, '2017-10-14', 222);
```

## Выполнение SQL-запросов, изменяющих схему созданной БД

#### Задание преподавателя:

1. В таблицу аэропортов добавить уникальный трехбуквенный код
2. Добавить учет расписаний рейсов
3. Реализовать единообразный учет персоналий (человек может быть пассажиром в одном рейсе и пилотом в другом)

Процедуру модификации схемы базы данных в соответствии с замечаниями  выполняет скрипт `altering.sql`. При этом стоило постараться внести изменения так, чтобы не потерять данные и сохранить целостность БД.
```sql
-- 
-- Add three-letter code for each airport
-- 

-- Add collumn "code"
ALTER TABLE "Airport" ADD COLUMN "code" char(3)
        UNIQUE CHECK("code" ~ '^[A-Z]{3}$');
-- Fill appropriate fileds
UPDATE "Airport" SET "code" = 'ALD' WHERE "id" = 1;
UPDATE "Airport" SET "code" = 'PUL' WHERE "id" = 2;
UPDATE "Airport" SET "code" = 'VNU' WHERE "id" = 3;
UPDATE "Airport" SET "code" = 'DOM' WHERE "id" = 4;
UPDATE "Airport" SET "code" = 'VIT' WHERE "id" = 5;
UPDATE "Airport" SET "code" = 'CHR' WHERE "id" = 6;
-- Add constraint
ALTER TABLE "Airport" ALTER COLUMN "code" SET NOT NULL;


-- 
-- Routing information
-- 
CREATE TABLE "Route" (
        "id" SERIAL PRIMARY KEY,
    "dest_id" int NOT NULL REFERENCES "Airport"("id"),
    "freq" interval NOT NULL,
    "introduced" date NOT NULL,
    "finished" date
) WITH (
  OIDS=FALSE
);

INSERT INTO "Route" (dest_id, freq, introduced) VALUES
(1, '1 day', '2017-10-01'),
(2, '1 day', '2017-10-01'),
(3, '1 day', '2017-10-01'),
(4, '1 day', '2017-10-01'),
(5, '1 day', '2017-10-01'),
(6, '1 day', '2017-10-01');

-- Direction to "Flight"
ALTER TABLE "Flight" ADD COLUMN "direction" boolean;
UPDATE "Flight" SET "direction" = false WHERE true;
ALTER TABLE "Flight" ALTER COLUMN "direction" SET NOT NULL;

ALTER TABLE "Flight" ADD COLUMN "route_id" INT REFERENCES "Route"("id");
-- Fill "route_id": R.id -> R.dest_id -> A.id
UPDATE "Flight" SET "route_id" = R."id" FROM "Route" R,
    "Airport" A WHERE "aiport_id" = A."id" AND R."dest_id" = A."id";

-- "route_id" instead of "aiport_id"
ALTER TABLE "Flight" DROP COLUMN "aiport_id",
    ALTER COLUMN "route_id" SET NOT NULL,
    ALTER COLUMN "plane_id" SET NOT NULL;

-- No more countries
ALTER TABLE "Airport" DROP COLUMN "country";

-- 
-- Client, Pilot -> Person and Pilot
-- 
CREATE TABLE "Person" WITHOUT OIDS AS (
    SELECT * FROM "Client"
);
CREATE SEQUENCE Person_id_seq;
ALTER SEQUENCE Person_id_seq RESTART WITH 8 OWNED BY "Person"."id";
ALTER TABLE "Person" ALTER COLUMN "id" SET DEFAULT nextval('Person_id_seq');
-- Add phones
ALTER TABLE "Pilot" ADD COLUMN "phone" varchar(20);
UPDATE "Pilot" SET "phone" = '89238233' WHERE "id" = 1;
UPDATE "Pilot" SET "phone" = '89991234567' WHERE "id" = 2;
UPDATE "Pilot" SET "phone" = '88128943409' WHERE "id" = 3;
UPDATE "Pilot" SET "phone" = '84759832000' WHERE "id" = 4;
UPDATE "Pilot" SET "phone" = '89211234567' WHERE "id" = 5;

-- Merge "Pilot" into "Person"
INSERT INTO "Person" (name, bday, phone)
    SELECT P."name", P."bday", P."phone" from "Pilot" P;
-- Add constraints
ALTER TABLE "Person" ADD PRIMARY KEY ("id"),
    ALTER COLUMN "name" SET NOT NULL,
    ALTER COLUMN "bday" SET NOT NULL,
    ALTER COLUMN "phone" SET NOT NULL,
    ADD CHECK("bday" >= '1910-01-01'),
    ADD UNIQUE("name", "bday", "phone");
-- Copy content of "Pilot" to "Pilot2"
CREATE TABLE "Pilot2" (
    "id" int PRIMARY KEY REFERENCES "Person"("id"),
    "rating" numeric(1) NOT NULL REFERENCES "Rating"("rating"),
    "old_id" int
) WITH (
    OIDS=FALSE
);
INSERT INTO "Pilot2" (id, rating, old_id)
    SELECT Pers.id, Pil.rating, Pil.id
    FROM "Person" Pers, "Pilot" Pil
    WHERE Pers.name = Pil.name
        AND Pers.bday = Pil.bday
        AND Pers.phone = Pil.phone;

-- Change constraint for "pilot_id"
ALTER TABLE "Flight" DROP CONSTRAINT "Flight_pilot_id_fkey";

-- Set new ids for "pilot_id"
UPDATE "Flight" SET "pilot_id" = P2."id" from "Pilot2" P2
    where "pilot_id" = P2."old_id";
-- Drop "old_id"
ALTER TABLE "Pilot2" DROP COLUMN "old_id";
-- Drop "Pilot" and rename "Pilot2"
DROP TABLE "Pilot";
ALTER TABLE "Pilot2" RENAME TO "Pilot";
-- Set FK constraint back
ALTER TABLE "Flight" ADD FOREIGN KEY ("pilot_id") REFERENCES "Pilot"("id"),
    ALTER COLUMN "pilot_id" SET NOT NULL;

-- "person_id" insted of "client_id"
ALTER TABLE "Ticket" ADD COLUMN "person_id" int REFERENCES "Person"("id");
UPDATE "Ticket" SET "person_id" = "client_id"
    FROM "Client", "Person" WHERE "Person"."id" = "Client"."id";
-- Also add NOT NULL constraint for "flight_id"
ALTER TABLE "Ticket" DROP COLUMN "client_id",
    ALTER COLUMN "flight_id" SET NOT NULL,
    ALTER COLUMN "person_id" SET NOT NULL;
-- No longer needed
DROP TABLE "Client";
```

В результате у меня получилась вот такая схема:

![Обновленная ER-диаграмма информационной системы](https://user-images.githubusercontent.com/10958284/55727974-b2572200-5a02-11e9-865d-15c14b62c523.png  "Обновленная ER-диаграмма информационной системы")

# Генерация тестовых данных

#### Задание

Сформировать набор данных, позволяющий производить операции на реальных объемах данных:

1. Реализовать в виде программы параметризуемый генератор, который позволит сформировать набор связанных данных в каждой таблице
2. Частные требования к генератору, набору данных и результирующему набору данных:
    1. количество записей в справочных таблицах должно соответствовать ограничениям предметной области
    2. количество записей в таблицах, хранящих информацию об объектах или субъектах должно быть параметром генерации
    3. значения для внешних ключей необходимо брать из связанных таблиц
        
## Исправление ошибок

В ходе выполнения данного задания были обнаружены ошибки проектирования схемы БД, которые не давали заносить желаемые данные.

Ограничение `CHECK ({flight|purchase}_date >= '2017-10-01'::date)` в "Flight" и "Ticket" соответственно. Необходимо удалить эти ограничения и добавить новые. SQL-запросы для исправления:
```sql
ALTER TABLE "Flight" DROP CONSTRAINT "Flight_flight_date_check",
                     ADD CHECK (flight_date >= '1990-01-01'::date);

ALTER TABLE "Ticket" DROP CONSTRAINT "Ticket_purchase_date_check",
                     ADD CHECK (purchase_date >= '1990-01-01'::date);
```

Следующая проблема касалась отсутствия ограничения `UNIQUE(person_id, flight_id, seat)` в "Ticket" после выполнения скрипта `altering.sql`. В результате переименования столбца client_id на person_id произошло удаление этого ограничения. Еще ошибка в том, что данное ограничение позволяет разным людям покупать билет на одно и то же место в одинаковом рейсе. Для исправления нужно добавить правильное ограничение. Однако тут же выяснилось, что скриптом insertions.sql были случайно занесены строчки, нарушающие ограничение уникальности. Одна из них должна быть удалена:
```sql
--- remove rows which viloate unique(flight_id, seat) constraint
WITH
ranked AS (
    SELECT id,
           flight_id, seat,
           row_number() OVER (
               PARTITION BY flight_id, seat order by seat
           ) AS rank
    FROM "Ticket"
)
DELETE FROM "Ticket" WHERE id IN (SELECT id FROM ranked WHERE rank > 1);
ALTER TABLE "Ticket" ADD UNIQUE (flight_id, seat);
```

Наконец, в таблице Plane совсем не были прописаны (забыты) ограничения с самого начала (см. скрип echo-avia.sql из П.1). Исправим:
```sql
ALTER TABLE "Plane" ADD UNIQUE (name, year),
                    ADD CHECK (year >= '1990-01-01'::date),
                    ADD CHECK (service_life >= 20),
                    ADD CHECK (speed >= 200);
```

## Сбор данных, используемых генератором

Таблицы "Flight", "Person", "Pilot", "Rating", "Route" и "Ticket" могут содержать полностью сгенерированные данные, не отражающие реально существующие объекты и субъекты. Например, чтобы генератор заполнил данными таблицу "Person", не нужны настоящие имена, фамилии, даты рождения и номера телефонов. Но желательно, чтобы информация об аэропортах и самолетах соответствовала действительности.

#### "Airport"

Данные для таблицы "Airport" взяты из базы `airports.csv` на сайте http://ourairports.com/data/ и отфильтрованы по столбцам: имя, широта, долгота, город и код страны. Выбраны только аэропорты в России с непустым именем города. Всего 951 записей.

#### "Plane"

Для "Plane" данные собраны из двух баз:

* Aircraft register data format - https://www.casa.gov.au/standard-page/data-files-field-definitions
* Aircraft Reference - https://www.faa.gov/licenses_certificates/aircraft_certification/aircraft_registry/releasable_aircraft_download

В первой собрана информация о реальных суднах. Там для одинаковых моделей самолетов встречаются различные года производства. Во второй базе содержится информация о характеристиках моделей самолетов: число пассажирских мест, крейсерская скорость в mph (к сожалению, не у всех самолетов есть эта характеристика) и тип судна.

Выборка произведена таким образом, чтобы в результирующий файл были занесены модели самолетов с уникальным именем и типом 5 (т.е. fixed wing multi engine), т.к. не нужны экзотические летательные аппараты. Всего получилась 251 запись.
Получившиеся .csv файлы для обеих таблиц хранятся в репозитории, в каталоге `4-data-generation`, директориях `airports` и `planes`. Там же есть .py скрипты для выборки данных из исходных .csv баз, сжатых с помощью gzip.

## Написание параметризированного генератора

Разработка генератора велась на языке Python (2.7) с использованием модулей, установленных дополнительно с помощью команды `pip install <module_name>`:

* psycopg2 для взаимодействия с API PostgreSQL;
* names для генерации имени и фамилии в таблице Person

  Проект состоит из следующих модулей:
* airport.py, flight.py, person.py, plane.py, rating.py, route.py, ticket.py — имена соответствуют названию таблиц, данные для заполнения которых создаются в этих модулях;
* common.py — содержит функции, которые используются в перечисленных выше модулях: каскадное удаление всех данных, выборка всех кортежей и их сравнение с новыми данными для вставки и т.п.
* generator.py — стартовый файл, ответственный за создание соединения с базой данных и передачи управления другим модулям в соответствии с аргументами командной строки
* argreader.py — обработка аргументов командной строки

Консольный интерфейс программы:
```
$ ./generator.py --help
usage: generator.py [-h] [--clear | -l | -n N] [--dbname DBNAME] [--user USER]
                    [--host HOST]
                    TABLE

Populate Avia database TABLE with N rows

positional arguments:
  TABLE             the name of a table to be modified

optional arguments:
  -h, --help        show this help message and exit
  --clear           clear the specified table
  -l, --list        list names of all tables
  -n N, --number N  number of rows to be inserted in the specified table

PostgreSQL options:
  --dbname DBNAME   the database name (default is "avia")
  --user USER       PostgreSQL user name to connect as (default is "postgres")
  --host HOST       name of a host to connect to (default is "localhost")
```

При запуске generator без аргументов выведется справка, также доступная при использовании опции -h (--help). Можно указать имя базы данных, пользователя и хоста, где доступна база со стандартным портом 5432. Важно, чтобы доступ был без пароля для указываемого пользователя — это настраивается в файле `/var/lib/pgsql/x.y/data/pg_hba.conf`, где `x.y` — версия PostgreSQL.

Основные опции генератора:
* `-n N` — сгенерировать по возможности N строк и вставить в таблицу TABLE;
* `--clear` — каскадное удаление данных в таблице TABLE;
* `-l` — выводит список всех подходящих значений для TABLE, т.е. имен таблиц базы данных (осуществляет запрос к БД и извлекает записи из служебной таблицы information_schema.tables), включая специальное имя "All" для осуществления вставки или удаления данных всех таблиц.

## Генерация тестовых данных

Например, чтобы заполнить таблицу Plane 23456 записями, нужно выполнить `./generator.py -n 23456 Plane`, а чтобы заполнить все таблицы, достаточно выполнить `./generator.py -n 100000 All` или `./generator.py All`

В первом случае программа использует число из аргумента опции -n для того, чтобы заполнить таблицу "Ticket". Во втором — это значение запрашивается интерактивно у пользователя.

Программа просматривает по порядку содержимое необходимых таблиц, и если данных в каких-то из них нет, то будет запрошено число строк, которое необходимо внести в таблицу.

Продемонстрируем работу генератора на примере выполнения вставки в общей сложности 366205 строк. Сперва очистим базу:
```
$ ./geneartor --clear All
Removing content from "Airport"...
Content was removed
Removing content from "Plane"...
Content was removed
Removing content from "Person"...
Content was removed
Removing content from "Rating"...
Content was removed
```

Затем запустим генератор для заполнения таблиц данными:
```
$ ./generator.py --dbname=test All
Enter rows count for "Ticket": 200000
"person" is empty
Enter rows count to insert into "person": 100000
Inserted 100000 rows to person
"flight" is empty
Enter rows count to insert into "flight": 50000 
"route" is empty
Enter rows count to insert into "route": 10000
"Airports" is empty
Enter rows count to insert into "airport": 951  
Inserted 951 rows to airport
Inserted 10000 rows to route
"pilot" is empty
Enter rows count to insert into "pilot": 5000
Enter rows count to insert into "rating": 3
1) Enter salary per hour: 10000
2) Enter salary per hour: 20000
3) Enter salary per hour: 30000
Inserted 3 rows to rating
Inserted 5000 rows to pilot
"plane" is empty
Enter rows count to insert into "plane": 251
Inserted 251 rows to plane
Inserted 50000 rows to flight
Inserted 200000 rows to ticket
```

Проверим число записей во всех таблицах после исполнения генератора:
```
avia=# SELECT relname, n_live_tup FROM pg_stat_user_tables ORDER BY relname;                          
 relname | n_live_tup 
---------+------------
 Airport |        951
 Flight  |      50000
 Person  |     100000
 Pilot   |       5000
 Plane   |        251
 Rating  |          3
 Route   |      10000
 Ticket  |     200000
(8 rows)
avia=# SELECT sum(n_live_tup) FROM pg_stat_user_tables;                    
  sum   
--------
 366205
(1 row)
```

# Язык SQL-DML

#### Задание

1. Выполните все запросы из списка стандартных запросов. Продемонстрируйте результаты преподавателю.
2. Получите у преподавателя и реализуйте SQL-запросы в соответствии с "индивидуальным" заданием. Продемонстрируйте результаты преподавателю.
3. Выполненные запросы `SELECT` сохраните в БД в виде представлений, запросы `INSERT`, `UPDATE` или `DELETE` - в виде ХП. Выложите скрипт в GitLab.

## Выполнение стандартных запросов

##### Выборка всех данных из каждой таблицы

Запрос имеет вид:
```sql
SELECT * FROM "имя_отношения";
```

##### Выборка данных из одной таблицы при нескольких условиях, с использованием логических операций, `LIKE`, `BETWEEN`, `IN` (не менее 3-х разных примеров)

Выберем все самолеты, чья скорость больше 600 км/ч и в чьем имени есть слово "company"
```sql
SELECT name, speed FROM "Plane"
    WHERE speed > 600 and name ILIKE '%company%';
```

Вывод всех самолетов, произведенных в 2007 году:
```sql
SELECT name, year FROM "Plane"
    WHERE year BETWEEN '2007-01-01'::date AND '2007-12-31'::date;
```

Получение самолетов с вместимостью от 100 по 200 пассажиров и сроком службы 27, 30 или 33 лет:
```sql
SELECT name, capacity, service_life FROM "Plane"
    WHERE capacity BETWEEN 100 AND 200 AND service_life IN (27, 30, 33);
```

##### Использование в запросе вычисляемое поле

Получим даты, после которых самолеты не должны использоваться без капитального ремонта:
```sql
SELECT year + (service_life::text || ' years')::interval
        AS expiration_date
    FROM "Plane";
```

Определим, кто является совершеннолетним:
```sql
SELECT name, bday,
        CASE WHEN age(bday) > '18 years'::interval
            THEN 'adult'
            ELSE 'minor'
        END AS adult
    FROM "Person";
```

##### Выборка всех данных с сортировкой по нескольким полям

Отсортировать билеты по увеличению номера рейса и уменьшению цены:
```sql
SELECT * FROM "Ticket" ORDER BY price DESC, flight_id ASC;
```

Получим список действующих маршрутов в порядке их создания:
```sql
SELECT * FROM "Route" WHERE finished IS NOT null ORDER BY introduced;
```

##### Запрос, вычисляющий несколько совокупных характеристик таблиц

Вывести средний возраст людей:
```sql
SELECT AVG(age(bday)) FROM "Person";
```

Найти время самого длительного рейса:
```sql
SELECT max(flight_duration) FROM "Flight";
```

##### Выборка данных из связанных таблиц

Получить информацию о пилотах:
```sql
SELECT name, bday, phone, rating FROM "Person" c JOIN "Pilot" USING(id);
```

Вывести людей, не совершавших ни одного полета (не купивших хотя бы одного билета):
```sql
SELECT name, phone FROM "Person" p LEFT JOIN "Ticket" t ON p.id = t.person_id
    WHERE t.person_id IS NULL;
```

##### Запрос, рассчитывающий совокупную характеристику с использованием группировки, наложите ограничение на результат группировки

Вывод людей, купивших больше двух билетов:
```sql
SELECT p.name, p.phone, COUNT(t.person_id) AS tickets
    FROM "Person" p JOIN "Ticket" t ON p.id = t.person_id
    GROUP BY p.name, p.phone, t.person_id
    HAVING COUNT(t.person_id) > 2
    ORDER BY tickets DESC;
```

Выясним id маршрутов, доход с которых превысил 500000 за все время:
```sql
SELECT flight_id, SUM(price) AS total_price
    FROM "Ticket"
    GROUP BY flight_id
    HAVING SUM(price) > 500000
    ORDER BY total_price DESC;
```

##### Пример использования вложенного запроса

Выведем список самолетов, чья вместимость меньше среднего показателя:
```sql
SELECT name, capacity FROM "Plane"
    WHERE capacity < (SELECT AVG(capacity) FROM "Plane");
```

Самый непопулярный маршрут тот, по которому самолеты летали преимущественно пустыми. Найдем город, в который совершались эти рейсы:
```sql
SELECT a.city FROM (
    SELECT sq.flight_id, sq.plane_id,
        (sq.tickets_cnt / p.capacity::float) AS load
        FROM (
            SELECT t.flight_id, f.plane_id, count(*) tickets_cnt
                FROM "Ticket" t JOIN "Flight" f ON t.flight_id = f.id
                GROUP BY t.flight_id, f.plane_id
        ) AS sq
        JOIN "Plane" p ON sq.plane_id = p.id
        ORDER BY load LIMIT 1
    ) AS bad
    JOIN "Flight" f ON f.id = bad.flight_id
    JOIN "Route" r ON r.id = f.route_id
    JOIN "Airport" a ON a.id = r.dest_id;
```

##### Изменить с помощью оператора `UPDATE` значения нескольких полей у всех записей, отвечающих заданному условию

Повысить зарплату для пилотов на 2500, зарабатывающих меньше 12000 в час:
```sql
UPDATE "Rating" SET salary_per_hour = salary_per_hour + 2000
    WHERE salary_per_hour < 12000;
```

Закрыть действующие маршруты, которые старше 26 лет:
```sql
UPDATE "Route" SET finished = CURRENT_DATE
    WHERE id IN (
        SELECT id
            FROM "Route"
            WHERE finished IS NULL
                  AND extract(years from age(introduced)) > 26
    );
```

##### Удалить с помощью оператора `DELETE` запись, имеющую максимальное (минимальное) значение некоторой совокупной характеристики

Добавление и удаление билета с максимальной ценой:
```sql
INSERT INTO "Ticket" (flight_id, seat, purchase_date, price, person_id)
    VALUES (7894, 4, '2017-09-20', 100000, 69888);
DELETE FROM "Ticket" WHERE price = (SELECT MAX(price) FROM "Ticket");
```

##### Удалить с помощью оператора `DELETE` записи в главной таблице, на которые не ссылается подчиненная таблица (используя вложенный запрос)

Удалим рейсы, на которые не куплены билеты:
```sql
DELETE FROM "Flight"
    WHERE id IN (
        SELECT f.id
        FROM "Flight" f LEFT JOIN "Ticket" t ON f.id = t.flight_id
        WHERE t.flight_id IS NULL
    );
```

## Индивидуальное задание

#### Вывести 5 пассажиров, которые совершили полеты на максимальном количестве разных самолетов за заданное время


```sql
SELECT id, name, bday, phone, planes_count
    FROM "Person" JOIN (
        SELECT t.person_id, COUNT(DISTINCT(f.plane_id)) AS planes_count
            FROM "Ticket" t JOIN "Flight" f on f.id = t.flight_id
            WHERE f.flight_date BETWEEN '2013-09-01' AND '2017-06-01'
            GROUP BY t.person_id
            ORDER BY planes_count DESC
            LIMIT 5
    ) as p ON id = person_id;
```

#### Вывести 10 аэропортов, в которые было совершено не более заданного количества рейсов за заданный промежуток времени


```sql
SELECT * FROM "Airport"
    WHERE id IN (
        SELECT a.id
        FROM "Airport" a
            JOIN "Route" r ON r.dest_id = a.id
            JOIN "Flight" f ON f.route_id = r.id
        WHERE f.flight_date BETWEEN '2015-03-03' AND '2015-09-09'
        GROUP BY r.id, a.id
        HAVING COUNT(a.id) < 3 LIMIT 10
    );

```

<!---
#### Вычислить рейтинг пилотов на основании максимального количества наиболее длинных рейсов


```sql

```
--->

## Сохранение запросов в БД

Запросы `SELECT` сохранить в БД в виде представлений. Для этого перед запросом прописывалась команда `CREATE VIEW`. Общий вид создания представлений:
```sql
CREATE [OR REPLACE] VIEW name AS query;

--- Пример
CREATE OR REPLACE VIEW avg_age AS
SELECT AVG(age(bday)) FROM "Person";
```

Запросы `INSERT`, `UPDATE` и `DELETE` сохранены в виде хранимых процедур (ХП). Для создания ХП использовался синтаксис:
```sql
CREATE [OR REPLACE] FUNCTION name() RETURNS rettype AS $$
query;
$$ LANGUAGE SQL;

--- Пример
CREATE OR REPLACE FUNCTION insert_expensive_ticket() RETURNS VOID AS $$
INSERT INTO "Ticket" (flight_id, seat, purchase_date, price, person_id)
    VALUES (7894, 4, '2017-09-20', 100000, 69888);
$$ LANGUAGE SQL;
```

Скрипт с представлениями и ХП находится в `5-dml/views_and_functions.sql`.

# SQL-программирование: ХП и триггеры

#### Задание

1. При создании полета проверять наличие самолета в данной точке и непересечение полетов по времени + N часов.
2. Автоматически пересчитывать рейтинг пилотов с учетом летного времени.

## Задача 1

Данные, добавляемые во "Flight", требуется проверить построчно перед вставкой. Для этого был создан триггер:

```sql
CREATE TRIGGER tg_on_new_flight BEFORE INSERT ON "Flight"
    FOR EACH ROW EXECUTE PROCEDURE check_new_flight();
```

Функция `check_new_flight()` выполняет проверки для каждого добавляемого кортежа. Назовем отдельный такой кортеж словом NEW, т.к. в PL/PGSQL для функций, возвращающих тип `trigger`, автоматически создаются переменные, одна из которых - NEW - содержит строку, переданную для вставки.

Сперва функция убеждается, что дата совершения рейса попадает во временные рамки, описанные маршрутом из NEW: указанная дата не должна предшествовать времени введения маршрута и следовать после даты закрытия маршрута. Эта проверка могла бы быть реализована отдельной функцией и указана в ограничении `CHECK` для "Flight".

Функция должна определить возможность вылета самолета из аэропорта согласно маршруту из NEW. Сначала выясняется местоположение last_airport_id для самолета из NEW, т.е. аэропорт, куда в последний раз самолет совершил рейс. Если ни одного рейса указанным самолетом не было совершено, то проверка окончена. В противном случае берется target_airport_id, соответствующий маршруту из NEW. Проверяется дополнительно:

* если аэропорт вылета и аэропорт назначения одинаков - ошибка;
* если самолет в "Эхо-Авиа", то рейс в target_airport_id может быть совершен;
* если самолет не в "Эхо-Авиа", то:
    + target_airport_id должен соответствовать обратному маршруту, т.е. самолету необходимо вернуться в "Эхо-Авиа", а иначе - ошибка;
    + также last_aiport_id должен быть тем же, что и аэропорт, указанный в маршруте из NEW. Например, если самолет в аэропорте с id=90, рейс совершается обратно в "Эхо-Авиа", то маршрут должен проходить через аэропорт 90, а не 385 или какой-то другой.

Следующее, на что отвечает `check_new_flight()`, - может ли быть совершен рейс в указанную дату? Если самолет вылетел в 13:00, длительность рейса - 2 часа, то обратный рейс не может состояться раньше, чем в (15:00 + N) часов, где N - время, необходимое на высадку пассажиров, предполетное обслуживание самолета, посадку других пассажиров и т.д.

Ниже приводится код функции, осуществляющей проверки согласно первой задаче:
```sql
CREATE OR REPLACE FUNCTION check_new_flight() RETURNS trigger AS $$
DECLARE
    N interval := '1 hour';

    last_fdate "Flight".flight_date%TYPE;
    last_fduration "Flight".flight_duration%TYPE;
    last_airport_id "Route".dest_id%TYPE; -- current aiport id
    target_route "Route";
    target_airport_id "Route".dest_id%TYPE; -- destination airport id
    frequency "Route".freq%TYPE;
    introduced "Route".introduced%TYPE;
    finished "Route".finished%TYPE;
    can_fly_after timestamp;
BEGIN
    SELECT * INTO STRICT target_route
        FROM "Route"
        WHERE id = NEW.route_id;
    IF (target_route.finished IS NOT NULL
        AND target_route.finished <= NEW.flight_date::date
        OR target_route.introduced > NEW.flight_date::date) THEN
        RAISE EXCEPTION 'Invalid flight date for the route (id=%)',
            NEW.route_id;
    END IF;

    SELECT f.flight_date, f.flight_duration,
            CASE WHEN f.direction THEN r.dest_id ELSE 0 END AS airport_id,
            r.freq, r.introduced, r.finished
        INTO last_fdate, last_fduration, last_airport_id,
            frequency, introduced, finished
        FROM "Flight" f
        JOIN "Route" r ON f.route_id = r.id
        WHERE plane_id = NEW.plane_id
        ORDER BY flight_date DESC 
        LIMIT 1;
    IF (FOUND) THEN
        IF (FALSE = NEW.direction) THEN
            target_airport_id := 0;
        ELSE
            target_airport_id := target_route.dest_id;
        END IF;

        IF (last_airport_id != 0 AND target_airport_id != 0) THEN
            RAISE EXCEPTION 'The flight must end in Echo-Avia';
        ELSIF (target_airport_id = last_airport_id) THEN
            RAISE EXCEPTION 'The plain (id=%) is '
                'already in the target airport (id=%)',
                NEW.plane_id, target_airport_id;
        ELSIF (last_airport_id != 0
            AND last_airport_id != target_route.dest_id) THEN
            RAISE EXCEPTION 'The airport (id=%) of departure does not go '
                'through the route', last_airport_id;
        END IF;
        
        can_fly_after := last_fduration + last_fdate + N;
        IF (NEW.flight_date < can_fly_after) THEN
            RAISE EXCEPTION 'The flight cannot be made '
                'at the specified time: too early';
        END IF;
    ELSE
        RAISE NOTICE 'It is the first flight for the plane (id=%)',
            NEW.plane_id;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

При множественной вставке во "Flight" *имеется* видимость предыдущих успешно обработанных строк. Так, приведенный ниже запрос не будет выполнен, т.к. второй кортеж вызывает исключение:
```
avia=# INSERT INTO "Flight" (pilot_id, plane_id, flight_date,
        flight_duration, direction, route_id) VALUES
    (566, 95, '2017-12-26 01:08:00', '11 hours', FALSE, 5629),
    (566, 95, '2017-12-26 12:00:00', '245 minutes', FALSE, 5985);
ERROR:  The flight cannot be made at the specified time: too early
CONTEXT:  PL/pgSQL function check_new_flight() line 56 at RAISE
```
Действительно, второй рейс не может быть совершен в 12:00, потому что, исходя из первого кортежа, самолет 95 вылетел в 1:08 с продолжительностью рейса 11 часов + N часов на обслуживание.

Ниже приводится упрощенный вывод содержимого таблицы "Flight", объединенной с "Route", до вставки:
```
test=# SELECT * FROM "Flight" JOIN "Route" ON route_id = "Route".id
test-# WHERE plane_id = 95 ORDER BY flight_date DESC LIMIT 2;
pilot|plane|    flight_date |durat|direct|route_id|dest_id|introduced|fin 
-----+-----+----------------+-----+------+--------+-------+----------+-----+
4815 |   95|2017-12-25 12:00|12:08|t     |    5629|    535|2017-10-28|
3433 |   95|2017-12-21 00:00|09:15|t     |    2321|    986|2017-09-02|
```

## Задача 2

Автоматический пересчет рейтинга пилотов выполняется после выполнения вставки или обновления данных во "Flight" - используется statement-level триггер:
```sql
CREATE TRIGGER tg_ratings AFTER INSERT OR UPDATE ON "Flight"
    FOR EACH STATEMENT EXECUTE PROCEDURE recalculate_ratings();
```

Рейтинг подсчитывается в зависимости от времени налета каждого пилота. Чтобы перевести множество времен во множество рейтингов, состоящее из кортежей отношения "Rating", может использоваться функция, например, `rr_linear_scale()`:

```sql
CREATE OR REPLACE FUNCTION
rr_linear_scale(ft double precision,
        ft_min double precision, ft_max double precision,
        rating_cnt smallint)
RETURNS smallint AS $$
DECLARE res smallint;
BEGIN
    res := trunc((ft - ft_min) / ((ft_max - ft_min) / rating_cnt));
    IF (res >= rating_cnt) THEN
        res := rating_cnt - 1;
    END IF;
    RETURN rating_cnt - res;
END;
$$ LANGUAGE plpgsql;
```

Эта функция принимает летное время `ft`, минимальное и максимальное значение из множества времен налета и число возможных рейтингов.

Функция `recalculate_ratings()` вызывается непосредственно триггером. Для каждого пилота вычисляется его общее время полетов. Далее получаем максимальное и минимальное значения времен полетов, а также число строк в таблице "Rating". Затем применяется функция rr_linear_scale() для каждой строчки первого запроса и из результата исключаются повторяющиеся строчки в таблице "Pilot". Наконец, выполняется изменение рейтингов для всех пилотов на новые.

```sql
CREATE OR REPLACE FUNCTION recalculate_ratings() RETURNS trigger AS $$
DECLARE
    
BEGIN
    WITH pilot_hours AS (
        SELECT pilot_id,
                extract(EPOCH FROM sum(flight_duration)) AS flying_time
            FROM "Flight" GROUP BY pilot_id
            ORDER BY flying_time DESC
    ), ph_stat AS (
        SELECT max(flying_time) AS ft_max, min(flying_time) AS ft_min
            FROM pilot_hours
    ), rating_cnt AS (
        SELECT COUNT(*) AS rating_cnt FROM "Rating"
    ), new_pilot AS (
        SELECT pilot_id, rr_linear_scale(
                    flying_time, ft_min, ft_max, rating_cnt
                ) AS new_rating
            FROM pilot_hours, ph_stat, rating_cnt
        EXCEPT
        SELECT * FROM "Pilot"
    )

    UPDATE "Pilot" SET rating = new_rating
        FROM new_pilot where id = pilot_id;
    
    RETURN NULL; -- is always ignored for statement-level tg fired AFTER
END;
$$ LANGUAGE plpgsql;
```

Рассмотрим пример работы триггера и процедур. Сперва в таблице "Pilot" были следующие кортежи:
```
tg=# SELECT * FROM "Pilot" WHERE ID IN (9, 10, 12, 8, 11);
id | rating 
----+--------
  8 |      2
  9 |      3
 10 |      1
 11 |      1
 12 |      2
```

Создадим все необходимые функции и триггер. Теперь вставим строчку в таблицу "Flight" и проверим новые рейтинги:
```
tg=# insert into "Flight"
tg-# (pilot_id, plane_id, flight_date, flight_duration, direction, route_id)
tg-# VALUES 
tg-# (11, 2, '2017-10-11 18:45:02', '3 hours 28 minutes', TRUE, 2);
INSERT 0 1
tg=# select * from "Pilot" where id in (9, 10, 12, 8, 11);
 id | rating 
----+--------
  8 |      3
  9 |      1
 10 |      3
 11 |      3
 12 |      3
```

Проверим время налета для каждого пилота:
```
tg=# SELECT pilot_id,
tg-#     extract(EPOCH FROM sum(flight_duration)) AS flying_time
tg-#     FROM "Flight" GROUP BY pilot_id
tg-#     ORDER BY flying_time DESC;
 pilot_id | flying_time 
----------+-------------
        9 |      100800
       10 |       21600
       11 |       19680
       12 |       14400
        8 |        7200
```

Таким образом, рейтинги подсчитываются согласно логике работы функции rr_linear_scale().

# Выводы

В ходе выполнения работы я применил на практике знания по основам проектирования схемы БД, способам нормализации отношений в БД.

Нормализация позволила получить такой проект базы данных, в котором каждый факт появляется лишь в одном месте, т.е. исключается избыточность информации. Таблицы, которые необходимо было нормализовать, разбивались на две и более, обладающие лучшими свойствами при включении, изменении и удалении данных. Данные действия позволят из-за улучшения схемы БД сократить ее размер (экономия памяти), а также исключить возможную противоречивость хранимых данных.

Однако известно, что у нормализованных баз данных так же имеется недостаток: при выборке информации из таблицы, необходимо производить множество операций присоединения других таблиц, связанных с той, из которой производится выборка. Это приводит к уменьшению производительности выполняемых запросов. Решением этой проблемы является операция денормализации, то есть намеренное приведение структуры базы данных в состояние, не соответствующее критериям нормализации. Кроме того, для выборки желаемой информации из нормализованной базы требуется составление менее тривиальных запросов.

Таким образом, не существует готового рецепта на все случаи жизни для проектирования базы данных, т.к. нужно хорошо знать предметную область (в данном случае – авиакомпания), чтобы схема хорошо ее описывала. Также требуется знание преимуществ и недостатков различных моделей БД, чтобы выбрать наиболее подходящую, а затем проектировать БД так, чтобы учитывались особенности этой модели БД.

С помощью языка описания данных SQL-DDL можно создать базу данных, описать и модифицировать ее структуру, определять ограничения целостности. Поддерживаются четыре базовые функции, обозначаемые с помощью акронима CRUD: create, read, update и delete.

Написание скриптов позволяет объединять набор команд, с помощью которых производится управление базой (например, описание схемы, заполнение данными или модификация имеющейся базы под обновленные требования). При этом я описывал сразу желаемый результат, но не сообщал, как именно то или иное действие должно быть выполнено. Т.е. DDL – это декларативный язык. То, насколько хорошо реализованы все операции, зависит уже от разработчиков конкретной СУБД. К тому же, в их руках и переносимость скриптов на языке DDL.

Для проектирования генератора использовался язык Python и адаптер psycopg2, являющийся оберткой над библиотекой libpq, которая предоставляет API к PostgreSQL. При реализации генераторая обнаруживались ошибки проектирования базы данных: где-то забыты желаемые ограничения целостности, где-то эти ограничения некорректны. Таблица "Plane", например, не допускает существования одинаковых самолетов, произведенных в один и тот же год. Возникали сложности с поиском данных для заполнения отношения "Plane", в результате чего такие справочные данные, как число пассажирских мест и крейсерская скорость в некоторых случаях проинициализированы случайным числом. Но самая большая проблема - сложность (и неоптимальность) алгоритма добавления строк в отношение - O(N^(2)), в результате чего вставка около 367000 строк заняло более часа.

DML (Data Manipulation Language – язык обработки данных) - часть языка SQL, ответственная за управление данными. Команды DML используются для написания запросов, с помощью которых данные можно читать, записывать, сортировать, фильтровать и т.п. Четырьмя основными командами DML являются SELECT, INSERT, UPDATE и DELETE.

"Код" некоторых запросов получался достаточно громоздким. При их написании я пытался оформлять запросы так, чтобы они как можно более просто читались. Полезно было использование EXPLAIN ANALYZE, когда возникала необходимость в сравнении скорости выполнения разных вариаций запроса.

При обработке данных нужно помнить о том, что операции со значением NULL имеют свои нюансы. Например, выполнение арифметических действий с NULL-операндами дают NULL-результат. Для проверки на NULL можно использовать IS [NOT] NULL. Отмечу, что в моей схеме БД все поля помечены как "NOT NULL", кроме "Route".finished.

ХП предоставляют возможность реализации более сложной, по сравнению с DML, обработки данных на стороне СУБД с помощью процедурного языка (в случае с PostgreSQL - PL/PGSQL). Помимо стандартных возможностей SQL, процедурный язык имеет операторы обработки ветвлений, циклов и т.д. Можно описывать различные вспомогательные функции, которые также можно использовать в SQL-запросах.

Преимущество использования хранимых процедур заключается в том, что они позволяют организовать интерфейс доступа к данным, и в случае изменений на серверной стороне, избежать необходимости переписывания клиентского приложения. ХП также способны ускорить обработку запросов за счет однократной компиляции и хранения откомпилированной ХП на стороне сервера. Кроме того, ХП применяют для уменьшения интенсивности сетевого взаимодействия, что выгодно в случае, когда идет большой поток запросов от пользователей

Но у ХП есть и недостатки. Например, необходимость поддержания актуальности используемых операций при изменении структуры базы данных.

Триггеры – механизм, выполняющий определенную процедуру в случае, если в указанной таблице происходит определенное действие. Основное назначение триггеров – проверка целостности данных и откат транзакций.

Отношение к использованию триггеров неоднозначно. С одной стороны, при условии правильного использования триггеры могут стать очень мощным механизмом. Основное их преимущество заключается в том, что стандартные функции сохраняются внутри базы данных и согласованно активизируются при каждом ее обновлении. С другой стороны, возникает вопрос целесообразности усложнения структуры БД. Можно забыть о том, какие есть триггеры, о деталях их реализации – что в будущем ведет ко множеству проблем, ведь триггеры могут переопределять поведение операций. Более того, в процессе выполнения одного триггера могут вызываться другие и так далее, вплоть до возникновения тупика.

Таким образом, выбор в пользу триггеров (как и любого другого инструмента) для поставленной задачи должен быть взвешенным, принимающим во внимание все возможные положительные и отрицательные стороны.