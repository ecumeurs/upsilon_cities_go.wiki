# DB and Migrations

## Update

To Update db you must add to a new migration to the migration folder with appropriate format: *YYYYMMDDHHMM_migration_name.sql* 

Once it's completed, don't forget to update *schema.sql*

## Application

When app starts it will check migration folder and last update in database and will apply appropriate migrations in turn.
Migrations will be applied in chronological order.

Note, on first start, system will attempt to load the schema instead. 

