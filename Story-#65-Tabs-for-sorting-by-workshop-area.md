### End User Documentation 

#### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-sort-by-workshop-area` branch.
2. Start your dev environment and click on the "Reserve Equipment" tab.
3. Click the "Workshop Category" dropdown menu and choose a category. Click "Search."
4. You should only see tools with the matching category. Verify that the items shown are the same as the ones you saw before applying the filter. You should not have access to any more tools than you had before you applied the filter (i.e. tools you are not authorized on).
5. Navigate to Admin > Events.
6. Click the "Event Type" dropdown menu and choose a type. Click "Search." Verify that the events listed match the category you selected. If there are no upcoming events, you can create one. Note that you will not see any events if there are no upcoming events with the same type. You can check an event's type by editing the event and seeing what is listed under "Type."

---

### Technical Documentation 

#### `models/event.rb`
- Added a "type options" hash to be referenced in the Event Type dropdown menu.

#### `routes/admin/agenda.rb`
- Added code to define and handle the event type, to be set by the Event Type dropdown menu. This premise is shared with `routes/admin/events.rb`.

#### `routes/admin/events.rb`
- Added code to define and handle the event type, to be set by the Event Type dropdown menu. This premise is shared with `routes/admin/agenda.rb`.

#### `routes/tools.rb`
- Added code to define and handle the workshop category, to be set by the Workshop Category dropdown menu.

#### `views/admin/agenda.erb.zip`
- Includes the partially developed features for the Agenda page. Archived so as to not interfere with other code.

#### `views/admin/events.erb`
- Created a dropdown menu with a search button. Allows for filtering events by their `Type`.

#### `views/tools.erb`
- Created a dropdown menu with a search button. Allows for filtering tools by their `Category`.