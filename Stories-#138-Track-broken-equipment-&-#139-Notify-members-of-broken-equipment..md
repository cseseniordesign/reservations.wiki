### End User Documentation 

#### Dev Testing Instructions (to be updated!)
1. Ensure you are on the most recent version of the `dev-track-broken-equipment-and-notify-impacted-members` branch.
2. Start your dev environment and log in with development2 so you have all permissions.
3. Navigate to the `Tools` tab under Admin.
4. Check a checkbox under the INOP column to mark a tool as an INOP tool. Then click the "Update Tools INOP Statuses" button. 
5. Navigate to the `Events` tab under Admin.
6. Click `New Event from Preset`
7. Check if the tool you marked as INOP is being displayed in the reservable tools boxes. (The tool should not be displayed.)
8. Navigate to `Reserve Equipment` tab.
9. Find tool that you marked as INOP and try to reserve the tool.
10. A message should be displayed telling you the tool is currently unavailable.



#### Production Testing Instructions. (to be updated!)
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 3-10 from the dev testing instructions above.
---

### Technical Documentation 

#### `routes/admin/tools.rb`
- Changes within the POST `/admin/tools/?` action:
    - Update tool INOP status. 
    - /////////////////////////////////////////////////add notify member via email////////////////////

#### `new_schema.sql`
- Included SQL script to add INOP column to resources table.

#### `views/admin/tools.erb`
- Added the INOP column to the tools table with a checkbox for each tool.
- Added the "Update Tools INOP Statuses" button. 

#### `views/admin/new_event.erb`
- Added check to see if tools are INOP and the ability to not display them if they are.

#### `views/reserve.erb`
- Added a message that tool is currently out of service if the tool is INOP.
- Prevents the submit button from showing so the user cannot reserve the tool if it is INOP.