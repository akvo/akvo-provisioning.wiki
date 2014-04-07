In order to connect to a MySQL database, you will need to set up an SSH tunnel rather than connecting directly. You will first need a user account and ssh key on the server - create a new issue in this repository to get that set up.

### Step 1: Create a tunnel

First, create the ssh tunnel, for example:

```
ssh -L12345:localhost:3306 carl@mysql.uat.akvo-ops.org
```

### Step 2: Connect to MySQL

Then, connect using your mysql client, but use '127.0.0.1' as the hostname. 

For example, to use the command-line client to connect to the RSR database using the RSR user:

```
mysql -u rsr -p -P12345 -h 127.0.0.1 rsr
```

This will connect you to whichever server you connected to in step 1.

You can use whichever client you normally use. The important thing is to 1) change the host to '127.0.0.1' and 2) configure the client to use port 12345.