# Лабораторна робота № 4 - Зберігання даних у Docker

## 1. Підготовка

Команда:

    docker info

Вивід:

    Client: Docker Engine - Community
     Version:    29.10.2
     Context:    default
     Debug Mode: false
     Plugins:
      buildx: Docker Buildx (Docker Inc.)
        Version:  v0.39.1
        Path:     /usr/libexec/docker/cli-plugins/docker-buildx
      compose: Docker Compose (Docker Inc.)
        Version:  v5.8.1
        Path:     /usr/libexec/docker/cli-plugins/docker-compose
      model: Docker Model Runner (Docker Inc.)
        Version:  v1.2.10
        Path:     /usr/libexec/docker/cli-plugins/docker-model

    Server:
     Containers: 0
      Running: 0
      Paused: 0
      Stopped: 0
     Images: 0
     Server Version: 29.10.2
     Storage Driver: overlayfs
      driver-type: io.containerd.snapshotter.v1
     Logging Driver: json-file
     Cgroup Driver: systemd
     Cgroup Version: 2
     Plugins:
      Volume: local
      Network: bridge host ipvlan macvlan null overlay
      Log: awslogs fluentd gcplogs gelf journald json-file local splunk syslog
     CDI spec directories:
      /etc/cdi
      /var/run/cdi
     Swarm: inactive
     Runtimes: io.containerd.runc.v2 runc
     Default Runtime: runc
     Init Binary: docker-init
     containerd version: 4c315d1b6e22360ebab31214e9e4302f503988df
     runc version: v1.5.3-0-g46365c62
     init version: de40ad0
     Security Options:
      apparmor
       Profile: default
      seccomp
       Profile: builtin
      cgroupns
     Kernel Version: 7.3.0-23-generic
     Operating System: Ubuntu 26.10
     OSType: linux
     Architecture: x86_64
     CPUs: 2
     Total Memory: 3.818GiB
     Name: kamila-dev
     ID: 675addcd-9ea9-42e3-94c3-928b178d2ff4
     Docker Root Dir: /var/lib/docker
     Debug Mode: false
     Username: kkkamillas
     Experimental: false
     Insecure Registries:
      127.0.0.0/8
      ::1/128
     Live Restore Enabled: false
     Firewall Backend: iptables
      EnableUserlandProxy: true
      UserlandProxyPath: /usr/bin/docker-proxy

## 2. Одна сторінка у двох вебсерверах

Команда:

    docker run -d --name "lab4-gorb-nginx" -p 8080:80 \
      -v "$PWD/html:/usr/share/nginx/html:ro" nginx:1.28

Вивід:

    Unable to find image 'nginx:1.28' locally
    1.28: Pulling from library/nginx
    5435b2dcdf5c: Pull complete
    400f8ac367e0: Pull complete
    6a7080264fc9: Pull complete
    f176d5d8a1c1: Pull complete
    63ef37274310: Pull complete
    4744f2344932: Pull complete
    39a24e95a1e9: Pull complete
    58cb5962d863: Download complete
    d245a399c084: Download complete
    Digest: sha256:146adea4768b83c607d0bdfa4188464e3da6e0a3ad4475db1d1d8f64f27c29cc
    Status: Downloaded newer image for nginx:1.28
    2e7bf883c0f8dc4f6479ff1cc7a32975d4c6a54e15656a1ac834419b9ccaba17

Команда:

    docker run -d --name "lab4-gorb-apache" -p 8081:80 \
      -v "$PWD/html:/usr/local/apache2/htdocs:ro" httpd:2.4-alpine

Вивід:

    Unable to find image 'httpd:2.4-alpine' locally
    2.4-alpine: Pulling from library/httpd
    c16bfa66b48b: Pull complete
    da0a1c98e295: Pull complete
    289d28ecbccb: Pull complete
    4f4fb700ef54: Pull complete
    54fd4f7d8081: Pull complete
    977bd1625036: Pull complete
    6a2692df188f: Pull complete
    280084cffc1f: Download complete
    7a89c0e1342e: Download complete
    Digest: sha256:5f1037c652aeef1cba075073b478cccb3427c3926acf939f838f3eba33425b34
    Status: Downloaded newer image for httpd:2.4-alpine
    c4267951871e9b287308eb64aa01f1f490a31d8f6fdf81dc5a8095eca5ddbd11

Команда:

    curl -fsS http://localhost:8080

Вивід:

    <!doctype html>
    <html lang="uk">
    <head>
      <meta charset="utf-8">
      <title>Lab 4 - Kamila Gorb</title>
    </head>
    <body>
      <h1>Системи віртуалізації та контейнеризації</h1>
      <p>Студентка: Kamila Gorb</p>
      <p>Спеціальність: 121 Інженерія програмного забезпечення</p>
      <p>Курс: 3, Група: 6.F2.25-pi-c2</p>
    </body>
    </html>

Команда:

    curl -fsS http://localhost:8081

Вивід:

    <!doctype html>
    <html lang="uk">
    <head>
      <meta charset="utf-8">
      <title>Lab 4 - Kamila Gorb</title>
    </head>
    <body>
      <h1>Системи віртуалізації та контейнеризації</h1>
      <p>Студентка: Kamila Gorb</p>
      <p>Спеціальність: 121 Інженерія програмного забезпечення</p>
      <p>Курс: 3, Група: 6.F2.25-pi-c2</p>
    </body>
    </html>

Команда:

    docker inspect "lab4-gorb-nginx" --format '{{json .Mounts}}'

Вивід:

    [{"Type":"bind","Source":"/home/kamila/labs/Docker/lab4/html","Destination":"/usr/share/nginx/html","Mode":"ro","RW":false,"Propagation":"rprivate"}]

Команда:

    docker inspect "lab4-gorb-apache" --format '{{json .Mounts}}'

Вивід:

    [{"Type":"bind","Source":"/home/kamila/labs/Docker/lab4/html","Destination":"/usr/local/apache2/htdocs","Mode":"ro","RW":false,"Propagation":"rprivate"}]

Адреса в браузері:

    http://localhost:8081

Команда:

    docker stop "lab4-gorb-nginx" "lab4-gorb-apache"

Вивід:

    lab4-gorb-nginx
    lab4-gorb-apache

Команда:

    docker rm "lab4-gorb-nginx" "lab4-gorb-apache"

Вивід:

    lab4-gorb-nginx
    lab4-gorb-apache

Команда:

    docker run -d --name "lab4-gorb-nginx" -p 8080:80 \
      --mount "type=bind,src=$PWD/html,dst=/usr/share/nginx/html,readonly" nginx:1.28

Вивід:

    329267bcccd444042f90ee6e743c6fd1182b44f2fab58f9c5cbb177ecffef643

Команда:

    docker run -d --name "lab4-gorb-apache" -p 8081:80 \
      --mount "type=bind,src=$PWD/html,dst=/usr/local/apache2/htdocs,readonly" httpd:2.4-alpine

Вивід:

    e9c1bba68bedb78d87f11444611e6b4e6c1b9741f38a22b54a8dc276f8aa8b17

Команда:

    curl -fsS http://localhost:8080

Вивід:

    <!doctype html>
    <html lang="uk">
    <head>
      <meta charset="utf-8">
      <title>Lab 4 - Kamila Gorb</title>
    </head>
    <body>
      <h1>Системи віртуалізації та контейнеризації test </h1>
      <p>Студентка: Kamila Gorb</p>
      <p>Спеціальність: 121 Інженерія програмного забезпечення</p>
      <p>Курс: 3, Група: 6.F2.25-pi-c2</p>
    </body>
    </html>

Команда:

    curl -fsS http://localhost:8081

Вивід:

    <!doctype html>
    <html lang="uk">
    <head>
      <meta charset="utf-8">
      <title>Lab 4 - Kamila Gorb</title>
    </head>
    <body>
      <h1>Системи віртуалізації та контейнеризації test </h1>
      <p>Студентка: Kamila Gorb</p>
      <p>Спеціальність: 121 Інженерія програмного забезпечення</p>
      <p>Курс: 3, Група: 6.F2.25-pi-c2</p>
    </body>
    </html>

Команда:

    docker inspect "lab4-gorb-nginx" --format '{{json .Mounts}}'

Вивід:

    [{"Type":"bind","Source":"/home/kamila/labs/Docker/lab4/html","Destination":"/usr/share/nginx/html","Mode":"","RW":false,"Propagation":"rprivate"}]

Команда:

    docker inspect "lab4-gorb-apache" --format '{{json .Mounts}}'

Вивід:

    [{"Type":"bind","Source":"/home/kamila/labs/Docker/lab4/html","Destination":"/usr/local/apache2/htdocs","Mode":"","RW":false,"Propagation":"rprivate"}]

## 3. Дані MySQL та PostgreSQL

Команда:

    vim mysql.env

Команда:

    vim postgres.env

Команда:

    docker volume create "lab4-gorb-mysql-data"

Вивід:

    lab4-gorb-mysql-data

Команда:

    docker volume create "lab4-gorb-postgres-data"

Вивід:

    lab4-gorb-postgres-data

Команда:

    docker run -d --name "lab4-gorb-mysql" --env-file mysql.env \
      -v "lab4-gorb-mysql-data:/var/lib/mysql" mysql:8.4

Вивід:

    Unable to find image 'mysql:8.4' locally
    8.4: Pulling from library/mysql
    ce3b48148394: Pull complete
    6ea7a7fdc7dc: Pull complete
    300dc7b9064e: Pull complete
    4233bdeaaf75: Pull complete
    78ebdd46f9b9: Pull complete
    014f527ef298: Pull complete
    b4a39ea62a2c: Pull complete
    15fdaecc91d8: Pull complete
    797d4034f708: Pull complete
    926823a4d034: Pull complete
    19acf65857a4: Download complete
    4a9080091260: Download complete
    Digest: sha256:40cbe63f35f4ebcf8261d4bf3eceabce8a7d0043fef38b36315206a0c91a60ea
    Status: Downloaded newer image for mysql:8.4
    7b3ac023f5faa11d9028c51cd14055c78692e103bdc7d1528d9807f4c5b27d33

Команда:

    docker run -d --name "lab4-gorb-postgres" --env-file postgres.env \
      -v "lab4-gorb-postgres-data:/var/lib/postgresql/data" postgres:17-alpine

Вивід:

    Unable to find image 'postgres:17-alpine' locally
    17-alpine: Pulling from library/postgres
    50fae9c942c2: Pull complete
    eeddd9e6ccef: Pull complete
    0acea3ff5eef: Pull complete
    da0a1c98e295: Already exists
    7246a447f5c5: Pull complete
    bb61f8e6075d: Pull complete
    574f973f7101: Pull complete
    70b1bfeec3f8: Pull complete
    213527543bc1: Pull complete
    ce171b17a857: Download complete
    67093b58b34e: Download complete
    Digest: sha256:84962f84a57fd2e6333de040999ad81cb6497e10bbf428579955fec06c5db325
    Status: Downloaded newer image for postgres:17-alpine
    0010913950f05111f7c31d4b2fde941c544f66a2cfdb6082580f2316c3582656

Команда:

    docker logs "lab4-gorb-mysql"

Вивід:

    2026-12-30 20:12:12+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13.1-1.el9 started.
    2026-12-30 20:12:14+00:00 [Note] [Entrypoint]: Switching to dedicated user 'mysql'
    2026-12-30 20:12:14+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 8.4.13.1-1.el9 started.
    2026-12-30 20:12:16+00:00 [Note] [Entrypoint]: Initializing database files
    2026-12-30T20:12:16.092231Z 0 [System] [MY-015017] [Server] MySQL Server Initialization - start.
    2026-12-30T20:12:16.097620Z 0 [System] [MY-013169] [Server] /usr/sbin/mysqld (mysqld 8.4.13) initializing of server in progress as process 79
    2026-12-30T20:12:16.097629Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.1'
    2026-12-30T20:12:16.136847Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
    2026-12-30T20:12:27.819813Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
    2026-12-30T20:13:10.653350Z 6 [Warning] [MY-010453] [Server] root@localhost is created with an empty password ! Please consider switching off the --initialize-insecure option.
    2026-12-30T20:13:30.119392Z 0 [System] [MY-015018] [Server] MySQL Server Initialization - end.
    2026-12-30 20:13:30+00:00 [Note] [Entrypoint]: Database files initialized
    2026-12-30 20:13:30+00:00 [Note] [Entrypoint]: Starting temporary server
    2026-12-30T20:13:30.583954Z 0 [System] [MY-015015] [Server] MySQL Server - start.
    2026-12-30T20:13:31.642041Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.13) starting as process 118
    2026-12-30T20:13:31.642052Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.1'
    2026-12-30T20:13:31.836955Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
    2026-12-30T20:13:36.968038Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
    2026-12-30T20:13:42.784095Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
    2026-12-30T20:13:42.785030Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
    2026-12-30T20:13:42.806382Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
    2026-12-30T20:13:43.026931Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Socket: /var/run/mysqld/mysqlx.sock
    2026-12-30T20:13:43.031682Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.13'  socket: '/var/run/mysqld/mysqld.sock'  port: 0  MySQL Community Server - GPL.
    2026-12-30 20:13:43+00:00 [Note] [Entrypoint]: Temporary server started.
    '/var/lib/mysql/mysql.sock' -> '/var/run/mysqld/mysqld.sock'
    2026-12-30 20:14:05+00:00 [Note] [Entrypoint]: Creating database lab4

    2026-12-30 20:14:05+00:00 [Note] [Entrypoint]: Stopping temporary server
    2026-12-30T20:14:05.564990Z 11 [System] [MY-013172] [Server] Received SHUTDOWN from user root. Shutting down mysqld (Version: 8.4.13).
    2026-12-30T20:14:07.765592Z 0 [System] [MY-010910] [Server] /usr/sbin/mysqld: Shutdown complete (mysqld 8.4.13)  MySQL Community Server - GPL.
    2026-12-30T20:14:07.765785Z 0 [System] [MY-015016] [Server] MySQL Server - end.
    2026-12-30 20:14:08+00:00 [Note] [Entrypoint]: Temporary server stopped

    2026-12-30 20:14:08+00:00 [Note] [Entrypoint]: MySQL init process done. Ready for start up.

    2026-12-30T20:14:09.196069Z 0 [System] [MY-015015] [Server] MySQL Server - start.
    2026-12-30T20:14:09.801128Z 0 [System] [MY-010116] [Server] /usr/sbin/mysqld (mysqld 8.4.13) starting as process 1
    2026-12-30T20:14:09.801140Z 0 [System] [MY-015150] [Server] Server version with update: '8.4.13.1'
    2026-12-30T20:14:09.884542Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
    2026-12-30T20:14:15.879842Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
    2026-12-30T20:14:20.903470Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
    2026-12-30T20:14:20.903820Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
    2026-12-30T20:14:20.946182Z 0 [Warning] [MY-011810] [Server] Insecure configuration for --pid-file: Location '/var/run/mysqld' in the path is accessible to all OS users. Consider choosing a different directory.
    2026-12-30T20:14:21.406458Z 0 [System] [MY-010931] [Server] /usr/sbin/mysqld: ready for connections. Version: '8.4.13'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server - GPL.
    2026-12-30T20:14:21.407911Z 0 [System] [MY-011323] [Server] X Plugin ready for connections. Bind-address: '::' port: 33060, socket: /var/run/mysqld/mysqlx.sock

Команда:

    docker logs "lab4-gorb-postgres"

Вивід:

    The files belonging to this database system will be owned by user "postgres".
    This user must also own the server process.

    The database cluster will be initialized with locale "en_US.utf8".
    The default database encoding has accordingly been set to "UTF8".
    The default text search configuration will be set to "english".

    Data page checksums are disabled.

    fixing permissions on existing directory /var/lib/postgresql/data ... ok
    creating subdirectories ... ok
    selecting dynamic shared memory implementation ... posix
    selecting default "max_connections" ... 100
    selecting default "shared_buffers" ... 128MB
    selecting default time zone ... UTC
    creating configuration files ... ok
    running bootstrap script ... ok
    sh: line 0: locale: not found
    2026-12-30 20:16:05.099 UTC [34] WARNING:  no usable system locales were found
    performing post-bootstrap initialization ... ok
    initdb: warning: enabling "trust" authentication for local connections
    initdb: hint: You can change this by editing pg_hba.conf or using the option -A, or --auth-local and --auth-host, the next time you run initdb.
    syncing data to disk ... ok


    Success. You can now start the database server using:

        pg_ctl -D /var/lib/postgresql/data -l logfile start

    waiting for server to start....2026-12-30 20:16:11.573 UTC [40] LOG:  starting PostgreSQL 17.12 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
    2026-12-30 20:16:11.588 UTC [40] LOG:  listening on Unix socket "/run/postgresql/.s.PGSQL.5432"
    2026-12-30 20:16:11.654 UTC [43] LOG:  database system was shut down at 2026-12-30 20:16:06 UTC
    2026-12-30 20:16:11.726 UTC [40] LOG:  database system is ready to accept connections
     done
    server started
    CREATE DATABASE


    /usr/local/bin/docker-entrypoint.sh: ignoring /docker-entrypoint-initdb.d/*

    waiting for server to shut down....2026-12-30 20:16:12.246 UTC [40] LOG:  received fast shutdown request
    2026-12-30 20:16:12.259 UTC [40] LOG:  aborting any active transactions
    2026-12-30 20:16:12.273 UTC [40] LOG:  background worker "logical replication launcher" (PID 46) exited with exit code 1
    2026-12-30 20:16:12.281 UTC [41] LOG:  shutting down
    2026-12-30 20:16:12.292 UTC [41] LOG:  checkpoint starting: shutdown immediate
    .2026-12-30 20:16:13.812 UTC [41] LOG:  checkpoint complete: wrote 935 buffers (5.7%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.804 s, sync=0.673 s, total=1.531 s; sync files=301, longest=0.012 s, average=0.003 s; distance=4339 kB, estimate=4339 kB; lsn=0/1942C20, redo lsn=0/1942C20
    2026-12-30 20:16:13.836 UTC [40] LOG:  database system is shut down
     done
    server stopped

    PostgreSQL init process complete; ready for start up.

    2026-12-30 20:16:13.994 UTC [1] LOG:  starting PostgreSQL 17.12 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit
    2026-12-30 20:16:13.996 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
    2026-12-30 20:16:13.996 UTC [1] LOG:  listening on IPv6 address "::", port 5432
    2026-12-30 20:16:14.031 UTC [1] LOG:  listening on Unix socket "/run/postgresql/.s.PGSQL.5432"
    2026-12-30 20:16:14.069 UTC [56] LOG:  database system was shut down at 2026-12-30 20:16:13 UTC
    2026-12-30 20:16:14.098 UTC [1] LOG:  database system is ready to accept connections

Команда:

    docker exec -it "lab4-gorb-mysql" mysql -uroot -p lab4

Вивід:

    Enter password:
    Welcome to the MySQL monitor.  Commands end with ; or \g.
    Your MySQL connection id is 8
    Server version: 8.4.13 MySQL Community Server - GPL

    Copyright (c) 2000, 2026, Oracle and/or its affiliates.

    Oracle is a registered trademark of Oracle Corporation and/or its
    affiliates. Other names may be trademarks of their respective
    owners.

    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

    mysql> CREATE TABLE student_record (
        ->   id INTEGER PRIMARY KEY,
        ->   full_name VARCHAR(100),
        ->   group_code VARCHAR(30)
        -> );
    Query OK, 0 rows affected (0.35 sec)

    mysql> INSERT INTO student_record VALUES (1, 'Kamila Gorb', '6.F2.25-pi-c2');
    Query OK, 1 row affected (0.06 sec)

    mysql> SELECT * FROM student_record;
    +----+-------------+---------------+
    | id | full_name   | group_code    |
    +----+-------------+---------------+
    |  1 | Kamila Gorb | 6.F2.25-pi-c2 |
    +----+-------------+---------------+
    1 row in set (0.01 sec)

    mysql> exit
    Bye

Команда:

    docker exec -it "lab4-gorb-postgres" psql -U postgres -d lab4

Вивід:

    psql (17.12)
    Type "help" for help.

    lab4=# CREATE TABLE student_record (
    lab4(#   id INTEGER PRIMARY KEY,
    lab4(#   full_name VARCHAR(100),
    lab4(#   group_code VARCHAR(30)
    lab4(# );
    CREATE TABLE
    lab4=# INSERT INTO student_record VALUES (1, 'Kamila Gorb', '6.F2.25-pi-c2');
    INSERT 0 1
    lab4=# SELECT * FROM student_record;
     id |  full_name  |  group_code
    ----+-------------+---------------
      1 | Kamila Gorb | 6.F2.25-pi-c2
    (1 row)

    lab4=# \q

## 4. Заміна контейнерів без втрати записів

Команда:

    docker stop "lab4-gorb-mysql" "lab4-gorb-postgres"

Вивід:

    lab4-gorb-mysql
    lab4-gorb-postgres

Команда:

    docker rm "lab4-gorb-mysql" "lab4-gorb-postgres"

Вивід:

    lab4-gorb-mysql
    lab4-gorb-postgres

Команда:

    docker run -d --name "lab4-gorb-mysql" --env-file mysql.env \
      --mount "type=volume,src=lab4-gorb-mysql-data,dst=/var/lib/mysql" mysql:8.4

Вивід:

    19e1b2aac3fdaba28eca13854c04ee200ab5d521d80c0991a6291d2b70d89c8f

Команда:

    docker run -d --name "lab4-gorb-postgres" --env-file postgres.env \
      --mount "type=volume,src=lab4-gorb-postgres-data,dst=/var/lib/postgresql/data" postgres:17-alpine

Вивід:

    d6533ffa499aa6fb0ec3612b732cd99dc3c660f8636e5ddc48a9aff039364af2

Команда:

    docker inspect "lab4-gorb-mysql" "lab4-gorb-postgres" --format '{{.Name}} {{.Id}}'

Вивід:

    /lab4-gorb-mysql 19e1b2aac3fdaba28eca13854c04ee200ab5d521d80c0991a6291d2b70d89c8f
    /lab4-gorb-postgres d6533ffa499aa6fb0ec3612b732cd99dc3c660f8636e5ddc48a9aff039364af2

Команда:

    docker exec -it "lab4-gorb-mysql" mysql -uroot -p lab4

Вивід:

    Enter password:
    Reading table information for completion of table and column names
    You can turn off this feature to get a quicker startup with -A

    Welcome to the MySQL monitor.  Commands end with ; or \g.
    Your MySQL connection id is 8
    Server version: 8.4.13 MySQL Community Server - GPL

    Copyright (c) 2000, 2026, Oracle and/or its affiliates.

    Oracle is a registered trademark of Oracle Corporation and/or its
    affiliates. Other names may be trademarks of their respective
    owners.

    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

    mysql> SELECT * FROM student_record;
    +----+-------------+---------------+
    | id | full_name   | group_code    |
    +----+-------------+---------------+
    |  1 | Kamila Gorb | 6.F2.25-pi-c2 |
    +----+-------------+---------------+
    1 row in set (0.01 sec)

    mysql> exit
    Bye

Команда:

    docker exec -it "lab4-gorb-postgres" psql -U postgres -d lab4

Вивід:

    psql (17.12)
    Type "help" for help.

    lab4=# SELECT * FROM student_record;
     id |  full_name  |  group_code
    ----+-------------+---------------
      1 | Kamila Gorb | 6.F2.25-pi-c2
    (1 row)

    lab4=# \q

## 5. VOLUME у власному образі

Команда:

    docker build -f Dockerfile.volume -t "kkkamillas/ubuntu-nginx:2.0" .

Вивід:

    [+] Building 8.9s (6/6) FINISHED
     => [internal] load build definition from Dockerfile.volume
     => => transferring dockerfile: 155B
     => [internal] load metadata for docker.io/kkkamillas/ubuntu-nginx:1.0
     => [auth] kkkamillas/ubuntu-nginx:pull token for registry-1.docker.io
     => [internal] load .dockerignore
     => => transferring context: 66B
     => CACHED [1/1] FROM docker.io/kkkamillas/ubuntu-nginx:1.0@sha256:132211d662661c77d6eb692421f6bd0b3e082bd74073aa26433453fd467c4cdd
     => => resolve docker.io/kkkamillas/ubuntu-nginx:1.0@sha256:132211d662661c77d6eb692421f6bd0b3e082bd74073aa26433453fd467c4cdd
     => exporting to image
     => => exporting layers
     => => exporting manifest sha256:491431874702af676a20806960766569d8b7db0556cd9c0906d97fcc8c3c133e
     => => exporting config sha256:d733140ade58549ad0e3e6847d96b24294062b0075632c0141ecb697b598a3ed
     => => exporting attestation manifest sha256:46178121a1dd5c939bf3d851abb60de83790a6a2f37c5c8412e10365e1910731
     => => exporting manifest list sha256:d11389e33f72413ce20341f116ac3f626a9f65641e0a762093c89e0117fc3237
     => => naming to docker.io/kkkamillas/ubuntu-nginx:2.0
     => => unpacking to docker.io/kkkamillas/ubuntu-nginx:2.0

Команда:

    docker run -d --name "lab4-gorb-auto" -p 8082:80 "kkkamillas/ubuntu-nginx:2.0"

Вивід:

    de7e5cee992f1de522e287e87cf1075ef05a682b2d2a7ad7ad30fa82a08fc474

Команда:

    docker inspect "lab4-gorb-auto" --format '{{json .Mounts}}'

Вивід:

    [{"Type":"volume","Name":"fb9b975608c1b213fdd3a467a70bf049f1686a5c8e3d2746f86d5d5d2d9a2ea9","Source":"/var/lib/docker/volumes/fb9b975608c1b213fdd3a467a70bf049f1686a5c8e3d2746f86d5d5d2d9a2ea9/_data","Destination":"/usr/share/nginx/html","Driver":"local","Mode":"","RW":true,"Propagation":""}]

Команда:

    curl -fsS http://localhost:8082

Вивід:

    <!doctype html>
    <html lang="uk">
    <head><meta charset="utf-8"><title>Lab 3 v1.1 — Kamila Gorb</title></head>
    <body><h1>Лабораторна робота 3</h1><p>Студентка: Каміла Горб | Група: 6.F2.25-pi-c2 | Варіант 1</p></body>
    </html>

Команда:

    docker stop "lab4-gorb-auto"

Вивід:

    lab4-gorb-auto

Команда:

    docker rm -v "lab4-gorb-auto"

Вивід:

    lab4-gorb-auto

Команда:

    docker volume create "lab4-gorb-content"

Вивід:

    lab4-gorb-content

Команда:

    docker run -d --name "lab4-gorb-own" -p 8083:80 \
      -v "lab4-gorb-content:/usr/share/nginx/html" "kkkamillas/ubuntu-nginx:2.0"

Вивід:

    b04c60d7b59faad752deca07eea74a1549b376358e46964d4909ec130cee216d

Команда:

    docker inspect "lab4-gorb-own" --format '{{json .Mounts}}'

Вивід:

    [{"Type":"volume","Name":"lab4-gorb-content","Source":"/var/lib/docker/volumes/lab4-gorb-content/_data","Destination":"/usr/share/nginx/html","Driver":"local","Mode":"z","RW":true,"Propagation":""}]

Команда:

    curl -fsS http://localhost:8083

Вивід:

    <!doctype html>
    <html lang="uk">
    <head><meta charset="utf-8"><title>Lab 3 v1.1 — Kamila Gorb</title></head>
    <body><h1>Лабораторна робота 3</h1><p>Студентка: Каміла Горб | Група: 6.F2.25-pi-c2 | Варіант 1</p></body>
    </html>

Команда:

    docker run -d --name "lab4-gorb-bind" -p 8082:80 \
      -v "$PWD/html:/usr/share/nginx/html:ro" "kkkamillas/ubuntu-nginx:2.0"

Вивід:

    a68ed892350cae6644df6d791f4f08e1b631723160dfa8b60b24b93bef1d4fdb

Команда:

    docker login

Вивід:

    Authenticating with existing credentials... [Username: kkkamillas]

    i Info → To login with a different account, run 'docker logout' followed by 'docker login'


    Login Succeeded

Команда:

    docker push "kkkamillas/ubuntu-nginx:2.0"

Вивід:

    The push refers to repository [docker.io/kkkamillas/ubuntu-nginx]
    45ea6013c727: Layer already exists
    14ecd3995e15: Pushed
    973cd1c1109b: Layer already exists
    44136fa355b3: Already exists
    7fd20529b074: Layer already exists
    2.0: digest: sha256:d11389e33f72413ce20341f116ac3f626a9f65641e0a762093c89e0117fc3237 size: 855

Команда:

    docker pull "kkkamillas/ubuntu-nginx:2.0"

Вивід:

    2.0: Pulling from kkkamillas/ubuntu-nginx
    Digest: sha256:d11389e33f72413ce20341f116ac3f626a9f65641e0a762093c89e0117fc3237
    Status: Image is up to date for kkkamillas/ubuntu-nginx:2.0
    docker.io/kkkamillas/ubuntu-nginx:2.0

Команда:

    docker image inspect "kkkamillas/ubuntu-nginx:2.0" --format '{{json .RepoDigests}}'

Вивід:

    ["kkkamillas/ubuntu-nginx@sha256:d11389e33f72413ce20341f116ac3f626a9f65641e0a762093c89e0117fc3237"]

Адреса в браузері:

    https://hub.docker.com/repository/docker/kkkamillas/ubuntu-nginx/general

## 6. Тимчасові файли tmpfs

Команда:

    docker run -d --name "lab4-gorb-memory" --tmpfs /scratch:size=16m \
      python:3.12-slim sleep infinity

Вивід:

    Unable to find image 'python:3.12-slim' locally
    3.12-slim: Pulling from library/python
    Digest: sha256:df5f432ededef71dda688441d1e57f631b2427541ac6cce5cf65da41745d3f76
    Status: Downloaded newer image for python:3.12-slim
    55b8e388f9e5766328b97b151fa0bd5d35fa553dc805a324b61d154e8d450ec4

Команда:

    docker exec "lab4-gorb-memory" sh -c 'echo temporary > /scratch/check.txt'

Команда:

    docker exec "lab4-gorb-memory" cat /scratch/check.txt

Вивід:

    temporary

Команда:

    docker inspect "lab4-gorb-memory" --format '{{.Id}}'

Вивід:

    55b8e388f9e5766328b97b151fa0bd5d35fa553dc805a324b61d154e8d450ec4

Команда:

    docker stop "lab4-gorb-memory"

Вивід:

    lab4-gorb-memory

Команда:

    docker start "lab4-gorb-memory"

Вивід:

    lab4-gorb-memory

Команда:

    docker inspect "lab4-gorb-memory" --format '{{.Id}}'

Вивід:

    55b8e388f9e5766328b97b151fa0bd5d35fa553dc805a324b61d154e8d450ec4

Команда:

    docker exec "lab4-gorb-memory" sh -c 'test ! -e /scratch/check.txt && echo "file absent"'

Вивід:

    file absent

## 7. Резервна копія та відновлення

Команда:

    docker stop "lab4-gorb-own"

Вивід:

    lab4-gorb-own

Команда:

    mkdir -p backup

Команда:

    docker run --rm \
      --mount "type=volume,src=lab4-gorb-content,dst=/data,readonly" \
      --mount "type=bind,src=$PWD/backup,dst=/backup" \
      python:3.12-slim tar -C /data -cf /backup/html.tar .

Команда:

    docker volume create "lab4-gorb-restored"

Вивід:

    lab4-gorb-restored

Команда:

    docker run --rm \
      --mount "type=volume,src=lab4-gorb-restored,dst=/data" \
      --mount "type=bind,src=$PWD/backup,dst=/backup,readonly" \
      python:3.12-slim tar -C /data -xf /backup/html.tar

Команда:

    docker run -d --name "lab4-gorb-restored-web" -p 8084:80 \
      --mount "type=volume,src=lab4-gorb-restored,dst=/usr/share/nginx/html" \
      "kkkamillas/ubuntu-nginx:2.0"

Вивід:

    cb83bf117c6434a5db92a60c093087b246d2fdc91a9bcccb50c632e70545a101

Команда:

    curl -fsS http://localhost:8084

Вивід:

    <!doctype html>
    <html lang="uk">
    <head><meta charset="utf-8"><title>Lab 3 v1.1 — Kamila Gorb</title></head>
    <body><h1>Лабораторна робота 3</h1><p>Студентка: Каміла Горб | Група: 6.F2.25-pi-c2 | Варіант 1</p></body>
    </html>

Адреса в браузері:

    http://localhost:8084

## 8. Безпечне завершення

Команда:

    docker ps -a --filter "volume=lab4-gorb-content"

Вивід:

    CONTAINER ID   IMAGE                          COMMAND                  CREATED          STATUS                     PORTS     NAMES
    b04c60d7b59f   kkkamillas/ubuntu-nginx:2.0    "nginx -g 'daemon of…"   21 minutes ago   Exited (0) 8 minutes ago             lab4-gorb-own

Команда:

    docker ps -a --filter "volume=lab4-gorb-restored"

Вивід:

    CONTAINER ID   IMAGE                         COMMAND                  CREATED         STATUS         PORTS                                     NAMES
    cb83bf117c64   kkkamillas/ubuntu-nginx:2.0   "nginx -g 'daemon of…"   5 minutes ago   Up 5 minutes   0.0.0.0:8084->80/tcp, [::]:8084->80/tcp   lab4-gorb-restored-web

Команда:

    docker ps -a --filter "name=lab4-gorb-"

Вивід:

    CONTAINER ID   IMAGE                         COMMAND                  CREATED          STATUS                     PORTS                                     NAMES
    cb83bf117c64   kkkamillas/ubuntu-nginx:2.0   "nginx -g 'daemon of…"   5 minutes ago    Up 5 minutes               0.0.0.0:8084->80/tcp, [::]:8084->80/tcp   lab4-gorb-restored-web
    55b8e388f9e5   python:3.12-slim              "sleep infinity"         14 minutes ago   Up 13 minutes                                                        lab4-gorb-memory
    a68ed892350c   kkkamillas/ubuntu-nginx:2.0   "nginx -g 'daemon of…"   20 minutes ago   Up 20 minutes              0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   lab4-gorb-bind
    b04c60d7b59f   kkkamillas/ubuntu-nginx:2.0   "nginx -g 'daemon of…"   21 minutes ago   Exited (0) 8 minutes ago                                             lab4-gorb-own
    d6533ffa499a   postgres:17-alpine            "docker-entrypoint.s…"   44 minutes ago   Up 44 minutes              5432/tcp                                  lab4-gorb-postgres
    19e1b2aac3fd   mysql:8.4                     "docker-entrypoint.s…"   44 minutes ago   Up 44 minutes              3306/tcp, 33060/tcp                       lab4-gorb-mysql
    e9c1bba68bed   httpd:2.4-alpine              "httpd-foreground"       2 hours ago      Up 2 hours                 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   lab4-gorb-apache
    329267bcccd4   nginx:1.28                    "/docker-entrypoint.…"   2 hours ago      Up 2 hours                 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   lab4-gorb-nginx

Команда:

    docker stop \
      "lab4-gorb-mysql" \
      "lab4-gorb-postgres" \
      "lab4-gorb-bind" \
      "lab4-gorb-memory" \
      "lab4-gorb-restored-web"

Вивід:

    lab4-gorb-mysql
    lab4-gorb-postgres
    lab4-gorb-bind
    lab4-gorb-memory
    lab4-gorb-restored-web

Команда:

    docker rm \
      "lab4-gorb-mysql" \
      "lab4-gorb-postgres" \
      "lab4-gorb-bind" \
      "lab4-gorb-memory" \
      "lab4-gorb-restored-web" \
      "lab4-gorb-own"

Вивід:

    lab4-gorb-mysql
    lab4-gorb-postgres
    lab4-gorb-bind
    lab4-gorb-memory
    lab4-gorb-restored-web
    lab4-gorb-own

Команда:

    docker volume rm \
      "lab4-gorb-mysql-data" \
      "lab4-gorb-postgres-data" \
      "lab4-gorb-content" \
      "lab4-gorb-restored"

Вивід:

    lab4-gorb-mysql-data
    lab4-gorb-postgres-data
    lab4-gorb-content
    lab4-gorb-restored

Команда:

    docker ps -a --filter "name=lab4-gorb-"

Вивід:

    CONTAINER ID   IMAGE              COMMAND                  CREATED       STATUS       PORTS                                     NAMES
    e9c1bba68bed   httpd:2.4-alpine   "httpd-foreground"       2 hours ago   Up 2 hours   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   lab4-gorb-apache
    329267bcccd4   nginx:1.28         "/docker-entrypoint.…"   2 hours ago   Up 2 hours   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   lab4-gorb-nginx

Команда:

    docker volume ls --filter "name=lab4-gorb"

Вивід:

    DRIVER    VOLUME NAME

Команда:

    docker stop lab4-gorb-nginx lab4-gorb-apache

Вивід:

    lab4-gorb-nginx
    lab4-gorb-apache

Команда:

    docker rm lab4-gorb-nginx lab4-gorb-apache

Вивід:

    lab4-gorb-nginx
    lab4-gorb-apache

Команда:

    docker ps -a --filter "name=lab4-gorb-"

Вивід:

    CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
