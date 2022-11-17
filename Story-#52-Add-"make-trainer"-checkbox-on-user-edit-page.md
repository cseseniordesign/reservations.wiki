### End User Documentation 

#### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-add-trainers-to-events` branch.
2. Go to the Users page on the website.
3. Start editing any user.
3. Scroll down and check the `Make Trainer` checkbox.
4. Click the `Update` button to finish editing the user.
5. Edit the user again, making sure the `Make Trainer` box is still checked.
6. Navigate to the Users table in the database.
7. Verify that the `is_trainer` column is set to `1` for the user you edited.
8. Uncheck the `Make Trainer` box and check to make sure the `is_trainer` column gets set back to `0`.

---

### Technical Documentation 

#### `models/user.rb`
- Defined methods to change the value of the `is_trainer` column in the database.

#### `routes/admin/users.rb`
- Added code that is activated when the `Make Trainer` box is checked when editing a user.

#### `views/admin/edit_user.erb`
- Implemented the `Make Trainer` UI element. The box is "checked" when `user.is_trainer == 1`.