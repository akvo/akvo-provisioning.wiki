In order to connect to a MySQL database, you will need to set up an SSH tunnel rather than connecting directly. You will first need a user account and ssh key on the server - create a new issue in this repository to get that set up.

### Connecting

First, create the ssh tunnel, for example:

```
ssh -L12345:localhost:3306 carl@mysql.uat.akvo-ops.org
```

Then, connect using your mysql client, but use '127.0.0.1' as the hostname. For example to connect to the RSR database using the RSR user:

```
mysql -u rsr -p -P12345 -h 127.0.0.1 rsr
```

This will connect you to whichever server you connected to in step 1.

The important thing is to 1) change the host to '127.0.0.1' and 2) configure the client to use port 12345.