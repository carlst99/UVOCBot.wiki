## Updating UVOCBot (the bot itself)

1. Stop the bot process
2. Copy the new binary in-place
3. Restart the bot process

## Updating UVOCBot.Api (the database abstraction layer/REST client)

1. Obtain a SQL Migration Script, where applicable
2. Stop the API process
3. Copy the new binary in-place
4. Apply the SQL migration
5. Restart the API process

### Get a SQL Migration Script

When you download a release package, the relevant SQL migration script should be included. If you want to make your own, use the following commands:

Command Line:

`dotnet ef migrations script --idempotent`

Visual Studio Package Manager

`Script-Migration -Idempotent`

Idempotent scripts are recommended, as you don't have to worry about versioning.

### Applying the Migration Script

Run the following command, replacing the relevant parameters:

`sudo mysql --user=user_name --password=your_password db_name < migrate.sql`