
### Technical Documentation 

#### Database
- Changes within the database:

Inserting scripts that contain the preset events that have the following fields.
       - `id` INT(11) NOT NULL,
       - `event_name` VARCHAR(255) NULL,
       - `description` VARCHAR(255) NULL,
       - `event_type_id` INT(11) NULL,
       - `max_signups` INT(11) NULL, 
       - `duration` INT(11) NULL,  (This is an integer of how many minutes the event should last. So a field with "60" would be an hour long.)
Inserted scripts for the join table between `preset_events` and `resources` called `preset_events_has_resources` to have access to the ids between the tables.