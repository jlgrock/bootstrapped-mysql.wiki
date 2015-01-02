First, make sure that your mysql is up and running.

Next, connect with the MySQL client or an Access interface.  To use the MySQL client, run the command `mysql <ip_address>` (you can find the IP address from [Managing the MySQL Instance](Managing-the-MySQL-Instance)).  A shortcut on OSX is to run `mysql -uroot -pmysecretpassword -h$(boot2docker ip) test`

Finally, you can run some simple queries to verify that the data exists and run some queries.  

Some checks you can run are the following:

* Check the tables
```
show tables;
```

* Select from the Persons table
```
SELECT * FROM PERSONS;
```
