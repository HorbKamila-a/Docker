# Лабораторна робота № 7 - Docker Swarm

## 1. Отримання стартера

Команда:

    git clone --depth 1 https://github.com/lisnayk/znu-lab-starters.git /tmp/znu-lab-starters

Вивід:

    Cloning into '/tmp/znu-lab-starters'...
    remote: Enumerating objects: 165, done.
    remote: Counting objects: 100% (165/165), done.
    remote: Compressing objects: 100% (120/120), done.
    remote: Total 165 (delta 27), reused 146 (delta 19), pack-reused 0 (from 0)
    Receiving objects: 100% (165/165), 10.22 MiB | 3.75 MiB/s, done.
    Resolving deltas: 100% (27/27), done.

Команда:

    cp -R /tmp/znu-lab-starters/conteinerization/labs/07-swarm/starter lab7

Команда:

    cd lab7

## 2. Інстанси EC2 та Docker Engine

Команда:

    chmod 600 ~/.ssh/vockey.pem

Команда:

    ls

Вивід:

    starter  user-data.sh

Команда:

    ls -la

Вивід:

    total 16
    drwxrwxr-x  3 kamila kamila 4096 Dec 31 01:03 .
    drwxrwxr-x 10 kamila kamila 4096 Dec 31 00:32 ..
    drwxrwxr-x  2 kamila kamila 4096 Dec 31 00:41 starter
    -rw-rw-r--  1 kamila kamila  315 Dec 31 01:03 user-data.sh

Команда:

    touch .gitignore

Команда:

    ssh -i ~/.ssh/vockey.pem ubuntu@32.192.72.196

Вивід:

    The authenticity of host '32.192.72.196 (32.192.72.196)' can't be established.
    ED25519 key fingerprint is: SHA256:FNtuD1PMHV6tx5PPcp5pPjgwn/bA9/fWIbHh6Ey2JHo
    This key is not known by any other names.
    Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
    Warning: Permanently added '32.192.72.196' (ED25519) to the list of known hosts.
    Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-1021-aws x86_64)

     * Documentation:  https://docs.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/pro

     System information as of Wed Dec 30 23:17:09 UTC 2026

      System load:  0.0               Temperature:           -273.1 C
      Usage of /:   40.6% of 6.61GB   Processes:             117
      Memory usage: 32%               Users logged in:       0
      Swap usage:   0%                IPv4 address for ens5: 172.31.18.188

    Expanded Security Maintenance for Applications is not enabled.

    4 updates can be applied immediately.
    4 of these updates are standard security updates.
    To see these additional updates run: apt list --upgradable

    Enable ESM Apps to receive additional future security updates.
    See https://ubuntu.com/esm or run: sudo pro status

    The programs included with the Ubuntu system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
    applicable law.

### Manager

Команда:

    cloud-init status --wait

Вивід:

    status: done

Команда:

    ls -l /var/tmp/docker-ready

Вивід:

    -rw-r--r-- 1 root root 0 Dec 30 23:00 /var/tmp/docker-ready

Команда:

    id -nG | grep -w docker

Вивід:

    ubuntu adm cdrom sudo dip lxd docker

Команда:

    docker --version

Вивід:

    Docker version 29.10.2, build 57d3ebd

Команда:

    docker ps

Вивід:

    CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

### Worker 1

Команда:

    cloud-init status --wait && ls -l /var/tmp/docker-ready && id -nG | grep -w docker && docker --version && docker ps

Вивід:

    status: done
    -rw-r--r-- 1 root root 0 Dec 30 23:00 /var/tmp/docker-ready
    ubuntu adm cdrom sudo dip lxd docker
    Docker version 29.10.2, build 57d3ebd
    CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

### Worker 2

Команда:

    cloud-init status --wait && ls -l /var/tmp/docker-ready && id -nG | grep -w docker && docker --version && docker ps

Вивід:

    status: done
    -rw-r--r-- 1 root root 0 Dec 30 23:00 /var/tmp/docker-ready
    ubuntu adm cdrom sudo dip lxd docker
    Docker version 29.10.2, build 57d3ebd
    CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

## 3. Ініціалізація кластера

Команда:

    PRIVATE_IP=$(hostname -I | awk '{print $1}')
    echo "$PRIVATE_IP"
    docker swarm init --advertise-addr "$PRIVATE_IP"

Вивід:

    172.31.18.188
    Swarm initialized: current node (tv4oyk75h3fpd3i4jcrb46i4w) is now a manager.

    To add a worker to this swarm, run the following command:

        docker swarm join --token <WORKER_TOKEN> 172.31.18.188:2377

    To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.

### Worker 1

Команда:

    docker swarm join --token <WORKER_TOKEN> 172.31.18.188:2377

Вивід:

    This node joined a swarm as a worker.

### Worker 2

Команда:

    docker swarm join --token <WORKER_TOKEN> 172.31.18.188:2377

Вивід:

    This node joined a swarm as a worker.

### Manager

Команда:

    docker node ls

Вивід:

    ID                            HOSTNAME           STATUS   AVAILABILITY   MANAGER STATUS   ENGINE VERSION
    tv4oyk75h3fpd3i4jcrb46i4w *   ip-172-31-18-188   Ready    Active         Leader           29.10.2
    03vkfsf5ijf0ppu72d7mrxluj     ip-172-31-24-89    Ready    Active                          29.10.2
    o7seyk7leg80ylpxfg8i9vplb     ip-172-31-31-71    Ready    Active                          29.10.2

## 4. Передача файлів на Manager

Команда:

    ssh -i ~/.ssh/vockey.pem ubuntu@32.192.72.196 "mkdir -p ~/lab7"

Команда:

    scp -i ~/.ssh/vockey.pem compose.yaml nginx.conf app.py ubuntu@32.192.72.196:~/lab7/

Вивід:

    compose.yaml    100% 1250     7.2KB/s   00:00
    nginx.conf      100%  443     3.0KB/s   00:00
    app.py          100% 6978    45.1KB/s   00:00

## 5. Розгортання стеку та балансування

Команда:

    cd ~/lab7

Команда:

    docker stack deploy -c compose.yaml lab7

Вивід:

    Since --detach=false was not specified, tasks will be created in the background.
    In a future release, --detach=false will become the default.
    Creating network lab7_app-net
    Creating config lab7_nginx_conf
    Creating config lab7_app_py
    Creating service lab7_proxy
    Creating service lab7_web
    Creating service lab7_redis

Команда:

    docker stack services lab7

Вивід:

    ID             NAME         MODE         REPLICAS   IMAGE                PORTS
    7yv64fxfn2k9   lab7_proxy   replicated   1/1        nginx:1.28-alpine    *:80->80/tcp
    0q143g9qiont   lab7_redis   replicated   1/1        redis:7.4-alpine
    t5y166cmt3i7   lab7_web     replicated   2/2        python:3.12-alpine

Команда:

    docker service ps --no-trunc lab7_proxy lab7_web lab7_redis

Вивід:

    ID                          NAME           IMAGE                                                                                        NODE               DESIRED STATE   CURRENT STATE            ERROR   PORTS
    rlrxpqlroo04gk5kyj2civ73s   lab7_proxy.1   nginx:1.28-alpine@sha256:a8b39bd9cf0f83869a2162827a0caf6137ddf759d50a171451b335cecc87d236    ip-172-31-31-71    Running         Running 30 seconds ago
    uwagg7obb2hjwxew0tdyopoz8   lab7_redis.1   redis:7.4-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe     ip-172-31-18-188   Running         Running 30 seconds ago
    n456bt29sem5havmaht7egcdv   lab7_web.1     python:3.12-alpine@sha256:3ed2b2d6f92e4b4fce1ae0ea0e6759f05799626387ec288962e947565ab7d3dc   ip-172-31-24-89    Running         Running 30 seconds ago
    3i91wis6rsm17rpljdztxhulm   lab7_web.2     python:3.12-alpine@sha256:3ed2b2d6f92e4b4fce1ae0ea0e6759f05799626387ec288962e947565ab7d3dc   ip-172-31-18-188   Running         Running 30 seconds ago

Адреса в браузері:

    http://32.192.72.196/

Команда:

    curl -I http://32.192.72.196/

Вивід:

    HTTP/1.1 501 Unsupported method ('HEAD')
    Server: nginx/1.28.3
    Date: Thu, 31 Dec 2026 00:11:38 GMT
    Content-Type: text/html;charset=utf-8
    Content-Length: 357
    Connection: keep-alive
    X-Proxy-Node: af7b832522c0

Команда:

    for i in 1 2 3 4 5 6; do curl -s http://32.192.72.196/; done

Вивід:

    version=1.0 node=ip-172-31-18-188 container=6c1cc95cf690 hits=2 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-18-188 container=6c1cc95cf690 hits=3 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-24-89 container=84fffd641a9c hits=4 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-24-89 container=84fffd641a9c hits=5 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-18-188 container=6c1cc95cf690 hits=6 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-18-188 container=6c1cc95cf690 hits=7 student=Kamila Gorb group=6.F2.25-pi-c2

## 6. Дренаж вузла

Команда:

    docker node update --availability drain ip-172-31-24-89

Вивід:

    ip-172-31-24-89

Команда:

    docker node ls

Вивід:

    ID                            HOSTNAME           STATUS   AVAILABILITY   MANAGER STATUS   ENGINE VERSION
    tv4oyk75h3fpd3i4jcrb46i4w *   ip-172-31-18-188   Ready    Active         Leader           29.10.2
    03vkfsf5ijf0ppu72d7mrxluj     ip-172-31-24-89    Ready    Drain                           29.10.2
    o7seyk7leg80ylpxfg8i9vplb     ip-172-31-31-71    Ready    Active                          29.10.2

Команда:

    docker service ps --no-trunc lab7_web

Вивід:

    ID                          NAME             IMAGE                                                                                        NODE               DESIRED STATE   CURRENT STATE                 ERROR   PORTS
    p2p8dzvtme997n9vbf3gu639b   lab7_web.1       python:3.12-alpine@sha256:3ed2b2d6f92e4b4fce1ae0ea0e6759f05799626387ec288962e947565ab7d3dc   ip-172-31-31-71    Running         Running about a minute ago
    n456bt29sem5havmaht7egcdv    \_ lab7_web.1   python:3.12-alpine@sha256:3ed2b2d6f92e4b4fce1ae0ea0e6759f05799626387ec288962e947565ab7d3dc   ip-172-31-24-89    Shutdown        Shutdown about a minute ago
    3i91wis6rsm17rpljdztxhulm   lab7_web.2       python:3.12-alpine@sha256:3ed2b2d6f92e4b4fce1ae0ea0e6759f05799626387ec288962e947565ab7d3dc   ip-172-31-18-188   Running         Running 11 minutes ago

Команда:

    docker node ls

Вивід:

    ID                            HOSTNAME           STATUS   AVAILABILITY   MANAGER STATUS   ENGINE VERSION
    tv4oyk75h3fpd3i4jcrb46i4w *   ip-172-31-18-188   Ready    Active         Leader           29.10.2
    03vkfsf5ijf0ppu72d7mrxluj     ip-172-31-24-89    Ready    Drain                           29.10.2
    o7seyk7leg80ylpxfg8i9vplb     ip-172-31-31-71    Ready    Active                          29.10.2

Команда:

    docker service ps lab7_web

Вивід:

    ID             NAME             IMAGE                NODE               DESIRED STATE   CURRENT STATE            ERROR   PORTS
    p2p8dzvtme99   lab7_web.1       python:3.12-alpine   ip-172-31-31-71    Running         Running 3 minutes ago
    n456bt29sem5    \_ lab7_web.1   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 3 minutes ago
    3i91wis6rsm1   lab7_web.2       python:3.12-alpine   ip-172-31-18-188   Running         Running 13 minutes ago

Команда:

    docker node update --availability active ip-172-31-24-89

Вивід:

    ip-172-31-24-89

Команда:

    docker node ls

Вивід:

    ID                            HOSTNAME           STATUS   AVAILABILITY   MANAGER STATUS   ENGINE VERSION
    tv4oyk75h3fpd3i4jcrb46i4w *   ip-172-31-18-188   Ready    Active         Leader           29.10.2
    03vkfsf5ijf0ppu72d7mrxluj     ip-172-31-24-89    Ready    Active                          29.10.2
    o7seyk7leg80ylpxfg8i9vplb     ip-172-31-31-71    Ready    Active                          29.10.2

## 7. Масштабування, оновлення та відкат

Команда:

    docker service scale lab7_web=4

Вивід:

    lab7_web scaled to 4
    overall progress: 4 out of 4 tasks
    1/4: running   [==================================================>]
    2/4: running   [==================================================>]
    3/4: running   [==================================================>]
    4/4: running   [==================================================>]
    verify: Service lab7_web converged

Команда:

    docker service ps lab7_web

Вивід:

    ID             NAME             IMAGE                NODE               DESIRED STATE   CURRENT STATE            ERROR   PORTS
    p2p8dzvtme99   lab7_web.1       python:3.12-alpine   ip-172-31-31-71    Running         Running 8 minutes ago
    n456bt29sem5    \_ lab7_web.1   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 8 minutes ago
    3i91wis6rsm1   lab7_web.2       python:3.12-alpine   ip-172-31-18-188   Running         Running 18 minutes ago
    napsqkkajdhj   lab7_web.3       python:3.12-alpine   ip-172-31-24-89    Running         Running 16 seconds ago
    vc8ly1veijwv   lab7_web.4       python:3.12-alpine   ip-172-31-24-89    Running         Running 16 seconds ago

Команда:

    docker service update --env-add APP_VERSION=2.0 lab7_web

Вивід:

    lab7_web
    overall progress: 4 out of 4 tasks
    1/4: running   [==================================================>]
    2/4: running   [==================================================>]
    3/4: running   [==================================================>]
    4/4: running   [==================================================>]
    verify: Service lab7_web converged

Команда:

    docker service ps lab7_web

Вивід:

    ID             NAME             IMAGE                NODE               DESIRED STATE   CURRENT STATE             ERROR   PORTS
    bto3uzzbhywy   lab7_web.1       python:3.12-alpine   ip-172-31-18-188   Running         Running 9 seconds ago
    p2p8dzvtme99    \_ lab7_web.1   python:3.12-alpine   ip-172-31-31-71    Shutdown        Running 9 seconds ago
    n456bt29sem5    \_ lab7_web.1   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 11 minutes ago
    s4xl5l1jthje   lab7_web.2       python:3.12-alpine   ip-172-31-24-89    Running         Running 15 seconds ago
    3i91wis6rsm1    \_ lab7_web.2   python:3.12-alpine   ip-172-31-18-188   Shutdown        Shutdown 1 second ago
    13s7yeuudwb5   lab7_web.3       python:3.12-alpine   ip-172-31-18-188   Running         Running 26 seconds ago
    napsqkkajdhj    \_ lab7_web.3   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 13 seconds ago
    7jtgkmybcdjl   lab7_web.4       python:3.12-alpine   ip-172-31-24-89    Running         Running 20 seconds ago
    vc8ly1veijwv    \_ lab7_web.4   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 7 seconds ago

Адреса в браузері:

    http://32.192.72.196/

Команда:

    for i in 1 2 3 4 5 6; do curl -s http://32.192.72.196/; done

Вивід:

    version=2.0 node=ip-172-31-24-89 container=230c9dec566f hits=11 student=Kamila Gorb group=6.F2.25-pi-c2
    version=2.0 node=ip-172-31-18-188 container=8157ffd7a438 hits=12 student=Kamila Gorb group=6.F2.25-pi-c2
    version=2.0 node=ip-172-31-18-188 container=8157ffd7a438 hits=13 student=Kamila Gorb group=6.F2.25-pi-c2
    version=2.0 node=ip-172-31-18-188 container=8157ffd7a438 hits=14 student=Kamila Gorb group=6.F2.25-pi-c2
    version=2.0 node=ip-172-31-24-89 container=25927aff3b16 hits=15 student=Kamila Gorb group=6.F2.25-pi-c2
    version=2.0 node=ip-172-31-24-89 container=25927aff3b16 hits=16 student=Kamila Gorb group=6.F2.25-pi-c2

Команда:

    docker service rollback lab7_web

Вивід:

    lab7_web
    rollback: manually requested rollback
    overall progress: rolling back update: 4 out of 4 tasks
    1/4: running   [==================================================>]
    2/4: running   [==================================================>]
    3/4: running   [==================================================>]
    4/4: running   [==================================================>]
    verify: Service lab7_web converged

Команда:

    docker service ps lab7_web

Вивід:

    ID             NAME             IMAGE                NODE               DESIRED STATE   CURRENT STATE                 ERROR   PORTS
    wxlhmydcgo7a   lab7_web.1       python:3.12-alpine   ip-172-31-24-89    Running         Running about a minute ago
    bto3uzzbhywy    \_ lab7_web.1   python:3.12-alpine   ip-172-31-18-188   Shutdown        Shutdown about a minute ago
    p2p8dzvtme99    \_ lab7_web.1   python:3.12-alpine   ip-172-31-31-71    Shutdown        Shutdown 6 minutes ago
    n456bt29sem5    \_ lab7_web.1   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 17 minutes ago
    zo861wa74xj0   lab7_web.2       python:3.12-alpine   ip-172-31-24-89    Running         Running 33 seconds ago
    s4xl5l1jthje    \_ lab7_web.2   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 33 seconds ago
    3i91wis6rsm1    \_ lab7_web.2   python:3.12-alpine   ip-172-31-18-188   Shutdown        Shutdown 6 minutes ago
    zcjvdee05ct3   lab7_web.3       python:3.12-alpine   ip-172-31-18-188   Running         Running 47 seconds ago
    13s7yeuudwb5    \_ lab7_web.3   python:3.12-alpine   ip-172-31-18-188   Shutdown        Shutdown 47 seconds ago
    napsqkkajdhj    \_ lab7_web.3   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 6 minutes ago
    l3xjmmvauyt2   lab7_web.4       python:3.12-alpine   ip-172-31-31-71    Running         Running about a minute ago
    7jtgkmybcdjl    \_ lab7_web.4   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown about a minute ago
    vc8ly1veijwv    \_ lab7_web.4   python:3.12-alpine   ip-172-31-24-89    Shutdown        Shutdown 6 minutes ago

Команда:

    for i in 1 2 3 4; do curl -s http://32.192.72.196/; done

Вивід:

    version=1.0 node=ip-172-31-24-89 container=e699314a3614 hits=17 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-18-188 container=a782a8875cd4 hits=18 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-18-188 container=a782a8875cd4 hits=19 student=Kamila Gorb group=6.F2.25-pi-c2
    version=1.0 node=ip-172-31-18-188 container=a782a8875cd4 hits=20 student=Kamila Gorb group=6.F2.25-pi-c2

## 8. Завершення роботи з ресурсами

Команда:

    docker stack rm lab7

Вивід:

    Removing service lab7_proxy
    Removing service lab7_redis
    Removing service lab7_web
    Removing config lab7_app_py
    Removing config lab7_nginx_conf
    Removing network lab7_app-net

Команда:

    docker service ls

Вивід:

    ID        NAME      MODE      REPLICAS   IMAGE     PORTS

### Worker 1

Команда:

    ssh -i ~/.ssh/vockey.pem ubuntu@54.196.211.233 "docker swarm leave"

Вивід:

    Node left the swarm.

### Worker 2

Команда:

    ssh -i ~/.ssh/vockey.pem ubuntu@18.208.219.53 "docker swarm leave"

Вивід:

    Node left the swarm.

### Manager

Команда:

    docker swarm leave --force

Вивід:

    Node left the swarm.
