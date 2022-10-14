### End User Documentation 

#### Dev Testing Instructions
1. Make sure you are on the most recent version of the `Development` branch.
2. Start your dev environment.
3. Navigate to `/new_members/`
4. Choose a new member orientation to sign up for
5. Fill out the form and verify that the fields of first name, last name, email, and university status exist.
6. After submitting the form, verify that the user you created is in the database along with an auto populated username based on the first initial of their first name, and first 5 letters of their last name. 
7. Attempt to create another user with the same name and verify that their auto generated username has a number appended onto the end, starting at 2 and increasing chronologically.
8. Ensure there are no errors in the console throughout your testing and that the page is still responsive on all screen sizes.

#### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/new_members/
2. Follow steps 4 and up from the dev testing instructions above.

---

### Technical Documentation 

#### `routes/admin/users.rb`
- Added a new constant list `EXPIRATION_DATE_SEARCH_OPERATIONS` which contains the operations that can be performed when searching by the membership expiration date (<, <=, >, >=, =).
- Changes within the `get /admin/users/?` route:
     - Added parameters for the first name, last name, email, tool authorization, expiration date, and expiration date operation.
     - Added logic to filter the search results by the above parameters if they are provided. First name, last name, and email are searched by contains not equals.
     - Passed these new parameters to the view file at the end.

#### `views/admin/users.erb`
- Changed the two columns that contain the search options to break at medium screen sizes instead of small.
- Added input fields for first name, last name, and email.
- Added a dropdown to select the expiration date search operation and a date picker input field to select the expiration date.
- Added a search button to initiate the search.
- Removed unnecessary javascript logic.
