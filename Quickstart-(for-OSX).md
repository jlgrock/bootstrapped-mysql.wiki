1. Make sure your [requirements](Requirements-(for-OSX)) are installed.
2. Open an OSX terminal window
3. Run `boot2docker init`

    _This will create a lightweight Linux Virtual Machine image within VirtualBox.  If this has already been created, it will throw an error which can be ignored._ 
4. run `boot2docker up`

     _This will start the virtual machine within VirtualBox._
5. run `docker run -d -p 3306:3306 --name b-mysql -e MYSQL_ROOT_PASSWORD=mysecretpassword -e MYSQL_DATABASE=test jlgrock/bootstrapped-mysql`

    _This will start up a server container and let it run in the background._
6. run `docker run -it --link b-mysql:mysql --rm mysql sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'`

    _This will start up a client container that will be running MySQL Shell and allow you to execute queries._
7. Execute your SQL queries
8. In the **MySQL shell**, type `exit` when you are done executing queries.
9. Run `docker kill b-mysql`

    _This will stop the mongo server container._
10. Run `docker rm b-mysql`

    _This will help to cleanup and avoid issues starting another container with the same name going forward._