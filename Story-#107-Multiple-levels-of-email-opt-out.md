### End User Documentation 

#### Dev Testing Instructions
1. If on a dev (local host) environment (i.e. not staging or production), make sure you are using the UNL VPN. This is necessary for emails to send properly.
2. Click the `My Account` button in the top right corner.
3. Make sure at least one of the `I no longer want to receive ____ emails` boxes is checked so you can test the opt-out functionality.
4. Click `Save`.
5. Navigate to Admin > Email.
6. Click `Compose`.
7. Select yourself as the only recipient. You can do this by selecting yourself under the `Specific User(s)` section.
8. Optional: select one of the preset emails so you don’t have to type anything later.
9. Click the `Select the Email Type:` dropdown menu and select one of the types you know you are not opted out of. Note: you can check your preferences on the `My Account` page.
10. Ensure there is text in both the Subject and Body fields.
11. **Double check you are the only selected recipient.**
12. Click `Send`.
13. You should have received the email at the address you have listed on your `My Account` page.
14. Compose another email, this time changing the Email Type to the one you have opted out of on the `My Account` page.
15. Ensure there is text in both the Subject and Body fields.
16. **Double check you are the only selected recipient.**
17. Click `Send`.
18. Ensure you did **not** receive the email.
19. Navigate to Admin > Users.
20. Find yourself and click `Edit`.
21. Under “Email Preferences,” ensure the boxes checked are the **opposite** of the boxes checked on your `My Account` page.
22. Change some of the boxes on your Edit page and ensure the changes are reflected on your `My Account` page.

#### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 2-22 from the dev testing instructions above.
---

### Technical Documentation 

#### `classes/emailer.rb`
- Associating email types with integer values. 
- Creating `type_name` method, which returns the email type name. 

#### `routes/admin/emails.rb`
- Changes within the POST `/admin/email/send/?` action:
    - Filtering email receivers based on the composed email type. 

#### `routes/admin/users.rb`
- Update the user's email preferences with opt-out checkboxes for each email type. 

#### `routes/auth.rb`
- Update the user's email preferences with opt-in checkboxes for each email type. 


#### `views/admin/edit_user.erb`
- Creating UI for opt-in checkboxes for each email type.
#### `views/admin/send_email.erb`
- Creating UI for selecting email type for the composed email.

#### `views/me.erb`
- Creating UI for opt-out checkboxes for each email type.

#### `new_schema.sql`
- adding SQL scripts. 
