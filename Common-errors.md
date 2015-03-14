## Error #1: Configuration file not found
When this error occurs, it means the system can't find any `config.php`-files in the directory the authentication server is installed in. To solve this problem, copy the contents of [the `config.php`-file here on Github](https://raw.githubusercontent.com/Cubition/AuthServer/master/config.php) and fill in the the correct database server information.

## Error #2: PDO-MySQL driver not found
This means you have not installed the MySQL driver for PDO. This driver is necessary, because it is used to connect to your user database. Without a connection to your user database, it is impossible to check if a player is really who he claims to be. To solve this problem, you can follow the steps on [the PDO installation page](http://php.net/manual/en/pdo.installation.php) on the PHP Wiki.

## Error #3: Could not connect to the specified MySQL host
If PHPAuth can't connect to the MySQL host, because either the host does not exist, the MySQL server is not started, the credentials are incorrect or the given user has not enough permissions for the set database, this error will show. To fix this, please review your `config.php`. You might have entered wrong connnection details. If everything seems correct but the error still shows up, there probably is something not okay with the MySQL server, eg. the given user can't open the specified database.