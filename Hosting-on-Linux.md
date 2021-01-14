These generic instructions should help you get UVOCBot up and running on a Linux-based host.

### Installing .NET 5

At a minimum, you need the **.NET 5 Runtime** and **ASP.NET Core 5 Runtime** packages. However, I'd recommend installing the SDK.

If you're installing using a package manager, head over to the [Microsoft Docs](https://docs.microsoft.com/en-nz/dotnet/core/install/linux) for information on installing .NET on Linux.

If you need to manually install .NET (for example, because it isn't available from your package manager), read the [Hosting on a Raspberry Pi](Hosting-on-a-Raspberry-Pi) page. The prerequisite packages are obviously distro-specific. Head to the [Microsoft Docs](https://docs.microsoft.com/en-nz/dotnet/core/install/linux) to check which prerequisites your distro will need installed.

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

### Installing UVOCBot

1. Create a directory to store the binaries. It's recommended, but not required to use the `/opt` pattern: `sudo mkdir /opt/uvocbot`
2. Download and extract a full installation package from the [latest release](https://github.com/carlst99/UVOCBot/releases/latest) into the installation directory
3. Make all of the binaries you just downloaded executable: `chmod 744 <file>`

*TODO:*
Run migration script\
Setup environment variables