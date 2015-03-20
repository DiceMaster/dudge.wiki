# Развёртывание Dudge для разработки #

1. Скачать и установить **JDK 7** + **IDE Netbeans**:

http://www.oracle.com/technetwork/java/javase/downloads/index.html

2. Скачать и установить **PostgreSQL**:

http://www.enterprisedb.com/products-services-training/pgdownload

При установке создаём схему по умолчанию - **postgres:password**

3. Скачать и установить **Git**:

http://git-scm.com/downloads

4. При помощи **Git** скачать проект Dudge с репозитория, используя команду:

`git clone https://code.google.com/p/dudge/`

5. Создать в PostgreSQL новую базу данных - **dudgedb**.

Выполнить для данной БД sql скрипты:
  * dudge/dudgedb/dudge-current.sql
  * dudge/dudgedb/initial\_data.sql

6. Установить JDBC4 Postgresql Driver
  * Скачиваем **JDBC4 Postgresql Driver**: http://jdbc.postgresql.org/download.html
  * Помещаем его в директорию: glassfish\lib

7. Поместить библиотеку **dtest.dll** в директорию **jdk\_folder/bin**. Например **C:\Program Files\Java\jdk1.7.0\_25\bin**.

8. Этот и дальнейшие шаги осуществляются в IDE Netbeans. Установить в Netbeans **плагин EJB и EAR** (на этом шаге также будет установлен сервер GlassFish):

![http://i49.fastpic.ru/big/2012/1205/ac/a5b2960aa7440c6765b1ab21201c02ac.png](http://i49.fastpic.ru/big/2012/1205/ac/a5b2960aa7440c6765b1ab21201c02ac.png)

9. Открыть проект **dudge**, выбрав опцию "Открыть необходимые проекты":

![http://i50.fastpic.ru/big/2012/1205/a1/8a02a20ab62bbebe45a9dff9c08c4fa1.png](http://i50.fastpic.ru/big/2012/1205/a1/8a02a20ab62bbebe45a9dff9c08c4fa1.png)

Аналогичным образом открыть проект **dudge-slave**

10. Разрешаем "проблему отсутствия сервера" следующим образом:
  * Добавить сервер...
  * GlassFish Сервер 3
  * Выбираем директорию, в которую был установлен GlassFish
  * На странице "Имя/местоположение домена" изменений не вносим

11. Разрешаем "проблему источника данных" следующим образом:
  * jdbc/dudge --> Добавить подключение...
  * На странице "Настройка соединения" изменений не вносим
  * На странице "Выбор схемы базы данных" изменяем схему на **public**

12. Запустить (F6) проекты **dudge-slave**, **dudge**. После запуска **dudge** в браузере должен открыться веб-интерфейс
