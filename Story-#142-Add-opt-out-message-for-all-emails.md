### End User Documentation 

#### Dev Testing Instructions
1. If on a dev (local host) environment (i.e. not staging or production), make sure you are using the UNL VPN. This is necessary for emails to send properly. NOTE: several IP addresses have been blocked from sending emails. It is entirely likely that none of the VPN servers will be able to send email. In this case, testing must occur on the staging/production environment.
1. Ensure you are on the latest version of the `dev-all-email-opt-out` branch.
2. Navigate to Admin > Users.
3. Find yourself and click `Edit`.
4. Under “Email Preferences,” make sure both the `General` and `Promotional` boxes are checked.
5. Click `Update`.
6. Navigate to Admin > Email.
7. Click `Compose`.
8. Select yourself as the only recipient. You can do this by selecting yourself under the `Specific User(s)` section.
9. Optional: select one of the preset emails so you don’t have to type anything later.
10. Click the `Select the Email Type:` dropdown menu and select `Promotional`.
11. Ensure there is text in both the Subject and Body fields.
12. **Double check you are the only selected recipient.**
13. Click `Send`.
14. You should have received the email at the address you have listed on your `My Account` page.
15. Ensure there is a message at the bottom of the email that says “If you no longer want to receive emails from us you can adjust your email preferences here.” Make sure the link takes you to your `My Account` page.
16. Navigate to Admin > Email.
17. Click `Compose`.
18. Select yourself as the only recipient. You can do this by selecting yourself under the `Specific User(s)` section.
19. Optional: select one of the preset emails so you don’t have to type anything later.
20. Click the `Select the Email Type:` dropdown menu and select `General`.
21. Ensure there is text in both the Subject and Body fields.
22. **Double check you are the only selected recipient.**
23. Click `Send`.
24. You should have received the email at the address you have listed on your `My Account` page.
25. Ensure there is a message at the bottom of the email that says “If you no longer want to receive emails from us, please email innovationstudio@unl.edu.”

#### Production Testing Instructions
1. Go to https://innovationstudio-manager.unl.edu/home/
2. Log in as an admin user, then follow steps 3-26 from the dev testing instructions above.
---

### Technical Documentation 

#### `routes/admin/emails.rb`
- Removed code related to the optional "include opt-out message" checkbox
- Implemented separate unsubscribe messages based on the email type.

#### `views/admin/send_email.erb`
- Removed the optional "include opt-out message" checkbox from the Send Email page.