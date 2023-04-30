### End User Documentation 

#### Dev Testing Instructions (Incomplete)
1. Ensure you are on the most recent version of the `dev-automate-member-check-in` branch.
2. Start your dev environment and log in with development2 so you have all permissions.
3. After login in with an admin account, navigate to the Events tab under Admin.

#### Production Testing Instructions (Incomplete)
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 3-14 from the dev testing instructions above.
---

### Technical Documentation (Incomplete)

#### `models/studio_space.rb`
- Creating StudioSpace model and connecting with ActiveRecord. 

#### `routes/admin/view_check_in.rb`
1- Changes within the GET `/admin/view_check_in/?` action:
    - Retrieving studio spaces' names from the database. 

2- Changes within the GET `/admin/view_check_in/studio_spaces/?` action:
    - Retrieving studios from the database. 

3- Changes within the POST `/admin/view_check_in/studio_spaces/?` action:
    - Creating a new studio space. 

4- Changes within the POST `/admin/view_check_in/studio_spaces/:studio_id/delete/?` action:
    - Deleting the selected studio. 

#### `routes/admin/view_check_in.rb`
1- Changes within the GET `/check_in/?` action:
    - Retrieving studio spaces' names from the database. 

#### `views/admin/manage_studio_spaces.erb`
- UI for managing studio spaces. 

#### `views/admin/view_check_in.erb`
- Adding the "Manage Studio Spaces" button.