### End User Documentation 

#### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-search-member-table` branch.
2. Start your dev environment and log in with development2 so you have all permissions.
3. Navigate to the Admin -> Users page
4. Verify there are fields to search by first name, last name, email, studio status, tool authorization, and expiration date. Also, make sure there is a search button.
5. Test out searching by all of these fields and make sure that the search results make sense with what you searched for.
     - Make sure when you click the search button that any values you entered in the fields stay there. For example, if you enter Austin in the first name and click search make sure when the page reloads it still says Austin in there.
     - The first name, last name, and email fields should search by contains and not equals.
     - Test out all of the operators for searching by expiration date. Development2 has an expiration date set at October 7, 2022, if you want to use that for testing. Some other users have expiration dates set but most do not.
6. Ensure that username is now a column in the table and that it is populated with usernames of the users.
7. Ensure there are no errors in the console throughout your testing and that the page is still responsive on all screen sizes.

#### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/login/ and log in with an account that has elevated permissions to view the Admin -> Users page.
2. Follow steps 3 and up from the dev testing instructions above.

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
- Added a username column to the table.


