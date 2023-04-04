# Features to be Included in Release #4
## Story #5 Member Sign-Up Information Updates
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `Development` branch.
2. Start your dev environment.
3. Navigate to `/new_members/`
4. Choose a new member orientation to sign up for
5. Fill out the form and verify that the fields of first name, last name, email, and university status exist.
6. After submitting the form, verify that the user you created is in the database along with an auto populated username based on the first initial of their first name, first 5 letters of their last name, and a number starting at 2 and counting up for each additional duplicate username. 
7. Attempt to create another user with the same name and verify that their auto generated username has a number appended onto the end, starting at 2 and increasing chronologically.
8. Ensure there are no errors in the console throughout your testing and that the page is still responsive on all screen sizes.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/new_members/
2. Follow steps 4 and up from the dev testing instructions above.

## Story #2 Member Sign-Up Captcha
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `Development` branch.
2. Start your dev environment and navigate to the page http://localhost:9393/new_members/.
     - Ensure you are on localhost specifically as google reCaptcha requires specific domains to be registered.
3. Select one of the sign up events to move forward to the sign up page.
4. Ensure that the reCaptcha is rendered at the bottom of the form.
5. Test the reCaptcha by both completing the verification and not completing the verification.
     - Ensure you still enter information for the member every time you test the reCaptcha.
     - reCaptcha data is stored in cache so not every attempt will require you to complete the puzzle associated.
6. You can verify the reCaptcha attempts by going to https://www.google.com/recaptcha/about/ and logging into the v3 Admin Console.
     - The admin portal can only display the previous days attempts.
7. Ensure no errors are thrown by the reCaptcha.

### Production Testing Instructions
1. Navigate to https://innovationstudio-manager.unl.edu/new_members/.
2. Repeat steps 3 and up from above.

## Story #19, #53, #123 Add attending checkbox
### Dev Testing Instructions
1. Ensure you are on the most recent version of the `dev-add-preset-reservations-and-complete-attendance-checkbox` branch.
2. Start your dev environment and log in with development2 so you have all permissions.
3. After login in with an admin account, navigate to the Events tab under Admin.
4. From the toolbox, click the Event Presets button, then create a new preset by clicking the "+ new preset" button.  
5. Select both from the tool authorization and reservation lists and save the new preset. 
6. Edit the created preset by changing both tool authorization and reservation lists.
7. Navigate to the Events page and create a new event from the newly created preset. 
8. Ensure that all reservation/authorization tools included in the preset are chosen by default on the new event page. Confirm that the checkbox next to tool reservation/authorization is checked to preserve the selected list.
9. Click on the event title to check the selected tools are saved.  
10. Login from another account and sign up for the newly created event. 
11. Login back to the admin account and navigate to the Events tab under Admin. 
12. Access the event signups list from the signups column. 
13. Take attendance on this page and save it. All tool permissions gained from this event will be deleted when unchecking a checked checkbox. 
14. Ensure that the attended member gets all tool permissions of all authorization tools selected in that event without interfering with pre-existing tool permissions.  

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 3-14 from the dev testing instructions above.

## Story #127 Changed forced logout time
### Dev Testing Instructions
1. Ensure you are on the most recent version of the `dev-trainer-on-agenda` branch.
2. Start your dev environment.
3. Change line 11 in `app.rb` file where it says `:expire_after =>` to 5 seconds
4. It should now read `:expire_after => 5` which will set the forced logout time to 5
5. Log into the website and wait five seconds.
6. Reload the page and confirm that it returns you to the logout screen.
7. Test again with 10 seconds instead of 5 seconds.
8. If both tests are successful, then undo changes and revert back to what it was `:expire_after => 12*30*24*60*60`
9. Ensure there are no bugs in the console or any obvious problems with the website.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Stay logged in for a year. 
3. If it does not log you out, congratulations!

## Story #130 Event Creation Input Validation Bug Fix
### Dev Testing Instructions
1. Ensure you are on the most recent version of the `dev-event-creation-input-validation` branch.
2. Start your dev environment and log in with development2, so you have all permissions.
3. Navigate to the Events tab under Admin.
4. Create a new event by clicking "+ New Event from Preset".
5. Ensure that you can not create an event without filling event title and dates. 
6. Edit the created event by clicking the event title from events page. 
7. Ensure that you can not edit an event without filling event title and dates. 

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 3-7 from the dev testing instructions above.

## Story #107 Multiple levels of email opt-out
### Dev Testing Instructions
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

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then Follow steps 2-22 from the dev testing instructions above.

## Story #106 Update event signup to support signup using code
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-add-code-to-event` branch.
2. Start your dev environment and log in with development2 so you have all permissions.
3. Navigate to the Admin -> Events page
4. Create a new event from a preset. Ensure that there is now an input field to enter a code. Enter a code, set the event to a time later today, then save it.
5. Create another new event and set it for another time later today but don't give it a code. 
6. Go to Manage Your Studio -> Trainings. 
    - Sign up for the event without the code and ensure it just signs you up without asking for a code. 
    - Sign up for the event with the code and ensure it prompts you to enter a code. If you enter the wrong code it should not let you sign up.
7. Go to Manage Your Studio and remove yourself from the signup lists for the event. Repeat step 6 on the Manage Your Studio -> Event Calendar page.
8. Ensure there are no errors in the console throughout your testing and that the page is still responsive on all screen sizes.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/login/ and log in with an account that has elevated permissions to view the Admin -> Events page.
2. Follow steps 3 and up from the dev testing instructions above.

## Story #65 Tabs for sorting by workshop area
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-sort-by-workshop-area` branch.
2. Start your dev environment and click on the "Reserve Equipment" tab.
3. Click the "Workshop Category" dropdown menu and choose a category. Click "Search."
4. You should only see tools with the matching category. Verify that the items shown are the same as the ones you saw before applying the filter. You should not have access to any more tools than you had before you applied the filter (i.e. tools you are not authorized on).
5. Navigate to Admin > Events.
6. Click the "Event Type" dropdown menu and choose a type. Click "Search." Verify that the events listed match the category you selected. If there are no upcoming events, you can create one. Note that you will not see any events if there are no upcoming events with the same type. You can check an event's type by editing the event and seeing what is listed under "Type."
7. Click the "Past" tab button located above "Upcoming Event Items."
8. Select any event type from the dropdown menu. Click "Search."
9. Verify that the event type you selected is preserved when navigating between pages using the pagination buttons under the events table.
10. Navigate to Admin > Agenda.
11. Use the "Go to another date" selection and select a different date. Click "Search."
12. Verify the date format is still displayed correctly (MM/DD/YYYY).
13. Click the "Workshop Category" dropdown and select a category. Click "Search."
14. Verify the correct tool reservations are listed.
15. Change both the date and workshop category. Click "Search." Verify that both fields are preserved.

## Story #113 Send email when vehicle information or membership status changes
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-add-vehicle-emails` branch (since the dev emails are not working perform this testing on the staging environment).
2. Log in with development2 so you have all permissions.
3. Navigate to the Admin -> Users page
4. Search for the user with the first name "Email". You should find a user named "Email Tester". Change the email of this user to your email.
5. Find the development user with your huskers email and set the expiration date to null and save. After that set the expiration date to an active date. You should get an activation email with steps for getting started and an attached parking map. If you have any vehicles added to your account you should also get a vehicle information email. The Email Tester user should also get this email.
6. Ensure that whenever you change your vehicle information in the My Account page that you also get a vehicle information email.
7. Change your development account's expiration date to expire tomorrow. Tomorrow at noon the Email Tester user should get an email saying that your user is expiring and that their parking information will need to be removed from passport parking.
8. Ensure there are no errors in the console throughout your testing and that the page is responsive on all screen sizes.

## Story #104 Create new event type "Scheduling"
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-new-event-scheduling` branch.
2. Start your dev environment.
3. Log in to a super user account.
4. Navigate to the new event page and check the box to create a private event.
5. Verify that the event appears correctly on the events table and on the calendar.
6. Log out of the super user account.
7. Log into a non-super user account.
8. Verify that the event does not appear on the events table or on the calendar.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Follow steps 3 and up from the dev testing instructions above.

## Story #99 Single button for membership renewing
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-single-button-for-renewing` branch.
2. Start your dev environment.
3. Underneath the Admin header click Users.
5. Click the edit button next to the user who's expiration date you would like to renew.
6. Scroll down to the bottom of the page and click the `Renew Membership` button.
7. Validate that the user's expiration date has been updated to be 30 days from the current day.
8. Ensure there are no errors in the console throughout your testing and that the page is still responsive on all screen sizes.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/.
2. Follow steps 3 and up from the dev testing instructions above.

## Story #98 Highlight expired members on agenda
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-highlight-expired-members-on-agenda` branch.
2. Have access to two separate accounts one expired and one still active.
- ensure at least one of these accounts is an admin account with access to the daily agenda.
3. On both accounts sign up for an event for the current day.
4. Check the agenda on the admin account.
- The expired accounts name should appear in red text where the active one will appear as normal.

## Story #101 Add preset emails
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-email-presets` branch.
2. Start your dev environment and log in with development2 so you have all permissions.
3. Navigate to the Admin -> Email page
4. Click the manage email presets button to navigate to the email presets page.
5. On the Manage Preset Emails page make sure there is a button to create a new preset and that there is a table showing the current presets. 
6. Click "new preset" and try to create a preset without filling out all of the required fields. Ensure that an error is flashed and that the preset is not created. 
7. Create a valid preset and ensure that you are redirected to the previous page and that you now see the preset in the table.
8. Edit the preset you just created and make sure the page loads pre-populated with all the information that you set when you created it. Edit the preset and make sure it updates. If you clear out the required fields and try to save you should get an error.
9. Ensure that you can delete the preset. Make sure that when you delete the preset it is removed from the database.
10. Go to compose an email and ensure there is a dropdown at the bottom of the page to select a preset email. Ensure that when you select a preset that the subject and body autofill based on the preset's information.
11. Ensure there are no errors in the console throughout your testing and that the page is responsive on all screen sizes.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/login/ and log in with an account that has elevated permissions to view the Admin -> Email page.
2. Follow steps 3 and up from the dev testing instructions above.

## Story #102 List event trainer on daily agenda
### Dev Testing Instructions
1. Make sure you are on the most recent version of the `dev-trainer-on-agenda` branch.
2. Start your dev environment.
3. Navigate to the events page
4. Create an event for the current date with a trainer.
5. Navigate to the admin/agenda page.
6. Confirm that the event created appears with the trainer listed as the last element in the table.

### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Follow steps 3 and up from the dev testing instructions above.