1. Make sure your [requirements for RedHat](Requirements-(for-Redhat-Linux)) or [requirements for Debian](Requirements-(for-Debian-Linux)) are installed.
2. Open a terminal window
5. Run `sudo docker run -d -p 3306:3306 --name b-mysql -e MYSQL_ROOT_PASSWORD=mysecretpassword -e MYSQL_DATABASE=test jlgrock/bootstrapped-mysql`

    _This will start up a server container and let it run in the background._
6. Run `sudo docker run -it --link b-mysql:mysql --rm mysql sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'`

    _This will start up a client container that will be running MySQL Shell and allow you to interact with it._
7. Execute your SQL queries
8. In the **MySQL shell**, type `exit` when you are done executing queries.
9. Run `sudo docker kill b-mysql`

    _This will stop the mongo server container._
10. run `sudo docker rm b-mysql` to cleanup

    _This will help to cleanup and avoid issues starting another container with the same name going forward._