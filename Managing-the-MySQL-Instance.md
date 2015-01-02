## Start Boot2Docker
Not required for Linux.  In Windows and OSX, you must start up the lightweight Linux virtual machine.  In Windows, open MSYS-git, also known as Git shell.  In OSX, open a terminal.

Type in the following:
* `boot2docker init` - it will create a lightweight linux virtual machine in VirtualBox
* `boot2docker up` - this will start the virtual machine

In windows, follow this up with the following command
* `boot2docker ssh` - this will allow you to ssh into the virtual machine so that you can execute docker commands

## Starting the Linux Container
To start the linux container for the MySQL instance, run the following command
`docker run -d -p 3306:3306 --name b-mysql -e MYSQL_ROOT_PASSWORD=mysecretpassword -e MYSQL_DATABASE=test jlgrock/bootstrapped-mysql` (In linux, you need to run this command using `sudo`).

## Finding the IP address
In Windows and OSX, you can do this using `boot2docker ip`.  This will be necessary for connecting to this instance.

##Stopping the Linux Container
To stop the Linux container, just run the following command `docker kill b-mysql` (In linux, you need to run this command using `sudo`).
