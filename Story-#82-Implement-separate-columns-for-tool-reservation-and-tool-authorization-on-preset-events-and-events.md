### End User Documentation 

#### Dev Testing Instructions
1. Ensure you are on the most recent version of the `dev-add-event-authorizations` branch.
2. Start your dev environment and log in with development2, so you have all permissions.
3. Navigate to the Events tab under Admin.
4. From the toolbox, click the Event Presets button, then create a new preset by clicking the "+ new preset" button.  
5. Select from the preset tool authorization list and save the new preset. 
6. Navigate to the Events page and create a new event from the newly created preset. 
7. Ensure that all authorization tools included in the preset are already chosen by default on the new event page, and confirm that the checkbox next to tool authorization is checked to preserve the selected list.
8. Edit the created event from Upcoming Event Items by clicking the title of the event, then modify the authorization tool list and save the updated event. 
9. To ensure that your updates have been saved, please click on the title of the event once more. 
10. To remove the event that you have created, navigate to the action column and select the delete button. 
11. Make sure that all records associated with the event have been properly removed from the `event_authorizations` table in the database.

#### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 3-10 from the dev testing instructions above.
---

### Technical Documentation 

#### `models/event.rb`
- adding relationship of type "has_many" to event_authorizations. 
- adding has_authorization method. 

#### `models/event_authorization.rb`
- created a new class named EventAuthorization connected to events and resources tables.

#### `routes/admin/events.rb`
- Changes within the GET `/admin/events/create/?` action:
    - grabbing all tools from the database and passing them to `admin/new_event.erb`

#### `routes/admin/emails.rb`
- Changes within the GET `/admin/email/send/?` action:
    - Grab all tools from database and pass to the view.
- Changes within the POST `/admin/email/send/?` action:
    - Logic only considers sending emails to users where their `space_status` does not contain "no_email".
    - Added logic for sending emails to all active users, all inactive users, and users with specific tool authorizations if the corresponding checkbox is checked. 
    - Added logic to append a message to the email with a link to opt out of future emails if the corresponding checkbox is checked.

#### `routes/admin/users.rb`
- Added "Membership Current (opted out of emails)" to `STUDIO_STATII` so that it shows in the dropdown on the edit user page.

#### `views/login.erb`
- Added a hidden field to store the value of `next_page` so that it can be posted to the controller along with the login form fields.

#### `new_schema.sql`
- Added `event_authorizations` table creation SQL script.

#### `views/admin/send_email.erb`
- Added labels and checkboxes for admins to select if they want to send emails to all active users, all inactive users, and all users with specific tool authorizations. Also added a multiple select field for the admins to select the tool authorizations from.
- Added a label and checkbox under the email body textarea for admins to check if they want to append a message to the email body letting the users know they can opt-out of future emails by clicking the link in the message.



