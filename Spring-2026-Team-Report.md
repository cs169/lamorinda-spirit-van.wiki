## Summary
<!-- 2-3 sentences for each of these sections -->

## Epics and Major Features Completed
### Epics
**(Ride) Duplicate A Ride** (New Functionality)
* User can click `Duplicate` button to get a pre-filled template of `New Ride`.
* See Issue #217 (sub-issues #233, #234, #235); PRs #254, #269, #270.
**(Rides, Passengers) Pagination** re-using DataTables (Functionality Update)
* Instead of having webpage froze and drearily waiting ~7 sec at `Passengers Index` or ~25 sec at `Rides Index` (do notice the web browsers hard-coded a 30-second response timeout) on their first boot, users (`dispatcher`/`admin`) now have almost instantaneous feedback when they start a new logged-in session fresh.
* **Tips**: To make `export` **CSV/Excel** still pull for all valid query (a.k.a. bypass hard-coded pagination limit 100), we made the decision to make a server-side rendering. However, as the query size goes big, worst case background process time would again be ~25 seconds, as of without pagination. (This will never time out though, since the webpage functions as usual after user triggers `export`. Nonetheless, it would be way better to switch to a rails-side rendering.)  (**Print (PDF)** is not affected; it will only process up to 100 entries and is expected.)
* See Issues #261 (forfeited; decided to NOT use `pagy` gem), #287, #312, #319; PRs #284, #313, #321.
**(Blazer) Reports** (Functionality Update)
* Admin has access to `Blazer` gem and run pre-coded `SQL` queries to download reports of various needs.
* This is separate from ruby-on-rails app development itself. For more info, see <!-- SOMEONE FILL THIS OUT PLZZZZZ -->.
### Features
**(Ride) Reorder Stops** (New Functionality)
* User can reorder stops (a.k.a. swap stop info) by clicking `↑` and `↓` arrows.
* See Issue #218, PR #223.
**(Ride) Selectively Add/Remove Stops** (Functionality Update)
* User can selectively `add/remove` stops by clicking individual `Add Stop`/`Delete Stop` buttons.
* See Issue #218, PR #223.
**(Driver) Clickable Links** of Phone Numbers and Addresses (Functionality Update)
* User can click the link to dial / navigate. We provide options of `Google Map`/`Apple Map` for drivers to choose from.
* See Issue #219, PR #222.
**(Shift) Notes - Save button Color and Size Change** (Functionality Update)
* We changed the `save button` to normal size, filled green.
* **Tips**: It would be better if it could `auto-save` user's inputs, since drivers might have to navigate away for info on other pages (on their mobile devices! That's why it becomes difficult for them to apply alternative techniques like opening new pages or so). Yet this functionality receives the least privilege.
* See Issue #227, PR #255.
**(Rides, Passengers) Button Layout** (Functionality Update)
* Instead of horizontally listing, we stack buttons vertically to save horizontal space. See more in discussion threads in PR.
* **Tips**: Consider an alternative design choice: instead of putting stacked buttons, we put an expandable button collector. Click to expand and see all 3 or 4 buttons.
* See PR #266.

## Future Work

## Advice and Notes to the Next Team

_Last updated by `@n1qqq`_