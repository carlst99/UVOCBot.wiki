These generic instructions should help you get UVOCBot up and running on a Linux-based host.

### Setting up the Database

1. UVOCBot utilises MySQL/MariaDB as a database provider. Kick things off by installing one of these using your package manager.\
For example, to install MariaDB using *apt*:
`sudo apt install mariadb-server`.
2. Begin the setup process by running `sudo mysql_secure_installation`.
    1. It is highly recommended that you set a root password.
    2. Since you'll be hosting off this database provider, it is also recommended to *remove anonymous users* and remove the *test database*.
3. Enter the mysql shell, by running `sudo mysql -u root -p`.
4. Create a new database for UVOCBot, by running `CREATE DATABSE <dbname>;`. You can use any name you like.
5. Optionally (but ***highly*** recommended), create a new user: `CREATE USER '<username>'@'localhost' IDENTIFIED BY '<password>';`.
6. Grant the new user permissions to access the new database: `GRANT ALL PRIVILEGES ON <dbname>.* TO '<username>'@'localhost';`
    1. :warning: Ideally, you would narrow the permission set granted to the user that UVOCBot will utilise.
7. Reload privileges using `FLUSH PRIVILEGES;`
8. `exit` the mysql shell and check that everything works, by entering the shell with the new user you created and ensuring it can see the database
    1. `sudo mysql -u <username> -p`
    2. `SHOW DATABASES;`