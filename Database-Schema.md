# Jamal Bot uses a SQLite database with 3 tables, people, quotes, and scoreboard. 

![jamal bot database schema](https://raw.githubusercontent.com/kpatino/jamal_bot/master/docs/images/database%20schema.png)

## people table
Uses the column name to store people who should have quotes
## quotes table
This table has 3 columns, id, name, and quote. The ID will be used to select a specific quote and delete it instead it by the actual quote. The name field is constrained to use names in the people table in order to ensure clean data. The quote field is self explanatory.
## scoreboard table
Planned to be used to store the Discord ID and the score in a record.
