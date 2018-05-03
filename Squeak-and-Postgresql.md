

 1. Setup and run Postgresql server (tested: 9.4 on windows) 

 2. get package Cryptography (MD5 class is needed) 
_http://www.squeaksource.com/Cryptography_

 3. get package PostgresV2 (first imageExtensions then PostgresqlV2)
_http://www.squeaksource.com/PostgresV2_


 4. open connection in Squaek with commands
```smalltalk
args := PGConnectionArgs
		hostname: 'localhost'
		portno: port
		databaseName: 'dbname'
		userName: 'username'
		password: 'password'.

connection := PGConnection new.
connection connectionArgs: args.
connection startup.
connection isConnected
```