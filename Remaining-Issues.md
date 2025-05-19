# Remaining Issues - Ordered by Priority

## ‼️High Priority

### [bug] Update Shift Feedback Redirection Logic

📝Description: Currently, when updating shift feedback, clicking the "Save" button will always redirect to the "today" page using today's date, regardless of the corresponding shift's date.

✅Suggestion: Use whatever redirection logic the "Back" button is using, which functions correctly.

🗣️Comment: It is unlikely that a driver will fill out shift feedback of another day, but just to make redirection logic consistent this is important to fix, should be an easy fix too.

***

### [bug] Fix Shift Timeline (#135)

📝Description: Right now if we have two shifts on the same day, only the second shift's timeline/note will appear.

✅Suggestion: Only allow one shift per driver per day.

🗣️Comment: This might self-resolve with model relation changes.

***

### [UI] Improve DataTable Page Buttons

📝Description: There is no need to display all page number buttons.

✅Suggestion: Display the last two pages and the next two pages, then use “...” to represent everything else.

🗣️Comment: Make sure this component does not move with the table itself.

## ⚠️Medium Priority

### [feat] Addresses Link to Google Map

📝Description: Make addresses that appear on driver's phone screen links to Google Map locations with the same addresses. This makes it easier for them to click and start navigating.

✅Suggestion: Replace text with hyperlink to Google Map page with modified URL that shows the corresponding location.

🗣️Comment: 

***

### [feat] Today's Drivers (#134)

📝Description: Right now drivers can see all other drivers. The customer requested a place where the drivers can only see all other drivers of a certain day (usually today). This saves them some scrolling.

✅Suggestion: Copy and modify the existing page with a date filter.

🗣️Comment: Remember to keep the current all driver page.

***

### [feat] Duplicate Ride (#45)

📝Description: The customer requested a feature where they can create a new ride by using an existing ride as template.

✅Suggestion: Have a "Duplicate" button for each ride that will take the user to ride creation page with prefilled info.

🗣️Comment: 

***

### [feat] Waitlist/Cancellation Views (#46)

📝Description: Create waitlist view, showing passengers that are on the waitlist. Create cancellation views, showing rides that were cancelled.

✅Suggestion: 

🗣️Comment: A lower priority choice is to add the functionality that identifies passengers who cancelled many times.

***

### [UI] Turn DataTable Checkboxes into Toggles in Separate Container

📝Description: Make DataTable column visibility into toggle buttons (and potentially search bars) and have them be on a separate container from the DataTable.

✅Suggestion: Have a button somewhere on the table that the user clicks, and a dropdown will show up with all the toggles. Or, do a side-by-side view where one side contains all the toggles and other filter options while the other side is the table.

🗣️Comment: 

## ☕️Low Priority

### [feat] Suggested Destinations (#57)

📝Description: When assigning rides, suggest destinations based on popular locations.

✅Suggestion: Make suggestions base off of ride history on most popular locations.

🗣️Comment: 

***

### [feat] Ride Drafting (#60)

📝Description: Rides can be draft rides for those that are scheduled far later, which need to be reconfirmed.

✅Suggestion: Contact the customer for more details.

🗣️Comment: We're not sure if this feature is needed anymore.

***

### [feat] Auto Send Emails to Drivers (#108)

📝Description: The dispatchers send emails to drivers to confirm schedules. This process should be able to be automated.

✅Suggestion: Email sending is already setup, so just generate content with a template and initiate the sending.

🗣️Comment: An alternative would be to show dispatchers the email content so they can copy over and manually send the emails.