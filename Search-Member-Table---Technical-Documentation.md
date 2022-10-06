## Technical Documentation 
### Story #7 - Search Member Table

#### routes/admin/users.rb
- Added a new constant list EXPIRATION_DATE_SEARCH_OPERATIONS which contains the operations that can be performed when searching by the membership expiration date (<, <=, >, >=, =).
- Within the get ‘/admin/users/?’ route:
     - Added parameters for the first name, last name, email, tool authorization, expiration date, and expiration date operation.
     - Added logic to filter the search results by the above parameters if they are provided.
     - Passed these new parameters to the view file at the end.

#### views/admin/users.erb
- Changed the two columns that contain the search options to break at medium screen sizes instead of small.
- Added input fields for first name, last name, and email.
- Added a dropdown to select the expiration date search operation and a date picker input field to select the expiration date.
- Added a search button to initiate the search.
- Removed unnecessary javascript logic.
