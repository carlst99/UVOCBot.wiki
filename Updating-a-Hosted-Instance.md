It's usually pretty simple:

1. Stop the bot process.
2. Copy the new binary in-place.
3. Restart the bot process.

However, if the database needs to be migrated there's another couple of steps that you need to perform while the bot process is stopped:

1. Obtain a SQL Migration Script. One should have been provided with the updated binary package you downloaded. However, you can produce your own if necessary, by running these commands while targeting the `Core` project:
    ```sh
    # dotnet CLI
    dotnet ef migrations script --idempotent
    # Visual Studio Package Manager
    Script-Migration -Idempotent
    ```

2. Apply the migration script
    ```
    sudo mysql --user=user_name --password=your_password db_name < migrate.sql
    ```