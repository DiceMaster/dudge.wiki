**Скачиваем и устанавливаем JDK**

**Скачиваем и устанавливаем glassfish в silent-режиме (answer.txt)
```
InstallHome.directory.INSTALL_HOME=/usr/glassfish3
```**

**Создаем rc-файл для автозапуска glassfish
```
#!/bin/bash
# description: Glassfish Start Stop Restart
# processname: glassfish
# chkconfig: 2345 20 80
JAVA_HOME=/usr/java/latest
export JAVA_HOME
PATH=$JAVA_HOME/bin:$PATH
export PATH
GLASSFISH_HOME=/usr/glassfish3/glassfish
GLASSFISH_USER=glassfish

case $1 in
start)
su $GLASSFISH_USER -c "$GLASSFISH_HOME/bin/asadmin start-domain domain1"
;;
stop)
su $GLASSFISH_USER -c "$GLASSFISH_HOME/bin/asadmin stop-domain domain1"
;;
restart)
su $GLASSFISH_USER -c "$GLASSFISH_HOME/bin/asadmin stop-domain domain1"
su $GLASSFISH_USER -c "$GLASSFISH_HOME/bin/asadmin start-domain domain1"
;;
esac
exit 0
```**

**Скачиваем и копируем postgresql-jdbc в glassfish/domains/domain1/lib/ext/**

**Устанавливаем postgresql из репозитория**

**Создаем БД из sql-файлов**

**Создаем пул соединений с БД
```
./asadmin create-jdbc-connection-pool \
        --datasourceclassname org.postgresql.ds.PGSimpleDataSource \
        --restype javax.sql.DataSource \
        --property portNumber=5432:Password=password:user=dudge:serverName=localhost:databaseName=dudgedb \
        dudgePool
```** Обеспечиваем доступ к пулу соединений к БД
```
./asadmin create-jdbc-resource --connectionpoolid dudgePool jdbc/dudge
```

**Создаем очередь сообщений для общения с решателем
```
./asadmin create-jms-resource --restype javax.jms.QueueConnectionFactory jms/solutionsQueueFactory
./asadmin create-jms-resource --restype javax.jms.Queue --property Name=dudgesolutions jms/solutionsQueue
```**

**Устанавливаем libdtest.so и dudge-dtest.jar в glassfish/domains/domain1/lib/ext/**

**Устанавливаем решатель dudgeSolver.ear
```
./asadmin deploy dudgeSolver.ear
```**

**Устанавливаем dudge.ear
```
./asadmin deploy dudge.ear
```**

