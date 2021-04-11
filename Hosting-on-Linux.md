These generic instructions should help you get UVOCBot up and running on a Linux-based host.

### Installing .NET 5

At a minimum, you need the **.NET 5 Runtime** and **ASP.NET Core 5 Runtime** packages. However, I'd recommend installing the SDK.

If you're installing using a package manager, head over to the [Microsoft Docs](https://docs.microsoft.com/en-nz/dotnet/core/install/linux) for information about installing .NET on Linux.

If you need to manually install .NET (for example, because it isn't available from your package manager), read the [Hosting on a Raspberry Pi](Hosting-on-a-Raspberry-Pi) page for a quick guide. The prerequisite packages are obviously distro-specific. Head to the [Microsoft Docs](https://docs.microsoft.com/en-nz/dotnet/core/install/linux) to check which prerequisites your distro will need installed.

### Setting up the Database

1. UVOCBot utilises **MariaDB** as a database provider, so grab it from your favourite package manager. Using `apt` as an example:
    ```
    sudo apt install mariadb-server
    ````

2. Begin the setup process:
    ```
    sudo mysql_secure_installation
    ```

    1. It is highly recommended that you set a root password.
    2. Since you'll be hosting off this database provider, it is also recommended to *remove anonymous users* and remove the *test database*.

3. Enter the mariadb shell, using the password you just set for the root user.
    ```
    sudo mysql -u root -p
    ```

4. Create a new database for UVOCBot. You can use any name you like.
    ```
    CREATE DATABASE <dbname>;
    ```

5. Optionally (but ***highly*** recommended), create a new user to interact with the database:
    ```
    CREATE USER '<username>'@'localhost' IDENTIFIED BY '<password>';
    ```

6. Grant the new user permissions to access the database:
    ```
    GRANT ALL PRIVILEGES ON <dbname>.* TO '<username>'@'localhost';
    ```

    1. :warning: Ideally, you would narrow the permission set granted to this user

7. Reload the privilege changes
    ```
    FLUSH PRIVILEGES;
    ```

8. `exit` the mariadb shell and check that everything works, by entering the shell with the new user you created and ensuring it can see the database
    ```
    sudo mysql -u <username> -p
    SHOW DATABASES;
    ```

### Installing UVOCBot

1. Create a directory to store the binaries. It's recommended, but not required to use the `/opt` pattern: `sudo mkdir /opt/uvocbot`
2. Download and extract a full installation package from the [latest release](https://github.com/carlst99/UVOCBot/releases/latest) into the installation directory
3. Make all of the binaries you just downloaded executable: `chmod 744 <file>`

*TODO:*
Run migration script\
Setup environment variables