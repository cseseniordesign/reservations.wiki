### End User Documentation


#### Dev Testing Instructions (in progress)

1. 

#### Production Testing Instructions (in progress)

1. 

---

### Technical Documentation (in progress)


#### `models/announcements.rb`
- Created the `Announcements` model

#### `new_schema.sql`
- /////////////**WRITE DOCUMENTATION FOR THIS**/////////////

#### `routes/admin/announcements.rb`
- Created Admin > Announcements page.
- Added the ability to post and delete an announcement. Only one announcement can exist at a time.
   - Added an error message when attempting to post an announcement with no text.
   - Added an error message when attempting to delete an announcement when there is not one to delete.

#### `views/admin/announcements.erb`
- Created a text box that shows the current announcement's text (if there is an announcement posted). Otherwise, the box is empty.
- Added buttons for posting and deleting an announcement.

#### `views/admin/home.erb`
- Fixed a bug involving the Admin home page's Email's `Manage` button linking to a nonexistent page.
- Added an `Announcements` button on the `Admin` page that can only be accessed by Super Users.

#### `views/navigation.erb`
- Added an `Announcements` button under the `Admin` tab that can only be accessed by Super Users.