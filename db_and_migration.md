# DB and Migrations

## Update

To Update db you must add to a new migration to the migration folder with appropriate format: *YYYYMMDDHHMM_migration_name.sql* 

Once it's completed, don't forget to update *schema.sql*

## Application

When app starts it will check migration folder and last update in database and will apply appropriate migrations in turn.
Migrations will be applied in chronological order.

Note, on first start, system will attempt to load the schema instead. 

## Data storage

When adding data to stored structs ( like grid, cities, and the like ;) ) There are several things to have in mind: 

* Are they necessary for sorting / filtering operation on fetch
  * To this, you ll mostly have to answer no, but there are few cases when it might be true, in that case, you'll have to create a new migration and alter database, update queries as appropriate and eventually add fetchers. 
* Otherwise: data need to be jsonified to be stored. Seek dbjsonify & dbunjsonify from <struct>_db.go and update them to handle your new data !
  * Mostly it will require updating db<Struct> struct and fill it / extract from it the new data. 

Bear in mind that IF data is interconnected with other struct, loading from DB won't recreate that connection ... So take necessary steps
(For example, loading the map from DB require also fetching cities from db, which in turn require fetching neighbourhood relationships and mapping all that in a coherent manner )


