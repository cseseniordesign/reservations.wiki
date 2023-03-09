### End User Documentation 

#### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-new-event-scheduling` branch.
2. Start your dev environment.
3. Log in as an admin user
4. 

#### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Follow steps 3 and up from the dev testing instructions above.

---

### Technical Documentation 

#### `views/admin/signup_list.erb`
- 


#### Database
- Changes within the database:
     - Added a new column to the `events` table to hold whether it is a public or private event. This value will default to public (1). Column added:
       - `public` TINYINT(1) DEFAULT 1
     - Inserted event type `Scheduling` into the `event_types` table for scheduling event creation. 

