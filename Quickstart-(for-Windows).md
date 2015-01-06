1. Make sure your [requirements](Requirements-(for-Windows)) are installed.
2. Once the applications have been installed, open MSYS-Git, also known as Git Bash.
3. In the **Git Bash**, run the command `boot2docker init`.

    _This will create a lightweight Linux Virtual Machine image within VirtualBox.  If this has already been created, it will throw an error which can be ignored._ 
4. In the **Git Bash**, run the command `boot2docker up`

    _This will start the virtual machine within VirtualBox._
5. In the **Git Bash**, run the command `boot2docker ssh` to connect to the **boot2docker Virtual Machine**

    _This will allow you to ssh into the Virtual Machine so that you can execute docker commands.  Please note that as soon as you ssh into the boot2docker Virtual Machine, you will not be able to run additional boot2docker commands.  You will need to open another Git Bash to do that._
6. In the **boot2docker Virtual Machine**, run the command `docker run -d -p 3306:3306 --name b-mysql -e MYSQL_ROOT_PASSWORD=mysecretpassword -e MYSQL_DATABASE=test jlgrock/bootstrapped-mysql`

    _This will start up a server container and let it run in the background._ 
7. In the **boot2docker Virtual Machine**, run the command `docker run -it --link b-mysql:mysql --rm mysql sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'`

    _This will start up a client container that will be running Mongo Shell and allow you to interact with it._
8. Execute your MySQL shell queries.
9. In the **MySQL shell**, type `exit` when you are done executing queries.

    _This will both exit the mongo shell, as well as delete the container that was executing the mongo queries._
9. In the **boot2docker Virtual Machine**, run `docker kill snp-mongodb` 

    _This will stop the mongo server container._
10. In the **boot2docker Virtual Machine**, run `docker rm snp-mongodb`

    _This will help to cleanup and avoid issues starting another container with the same name going forward._