## Summary
<!-- 2-3 sentences for each of these sections -->

## Epics and Major Features Completed
### Epics
**(Ride) Duplicate A Ride** (New Functionality)
* User can click the `Duplicate` button to get a pre-filled template of `New Ride`.
* See Issue [#217](https://github.com/cs169/lamorinda-spirit-van/issues/217) (sub-issues [#233](https://github.com/cs169/lamorinda-spirit-van/issues/233), [#234](https://github.com/cs169/lamorinda-spirit-van/issues/234), [#235](https://github.com/cs169/lamorinda-spirit-van/issues/235)); PRs [#254](https://github.com/cs169/lamorinda-spirit-van/pull/254), [#269](https://github.com/cs169/lamorinda-spirit-van/pull/269), [#270](https://github.com/cs169/lamorinda-spirit-van/pull/270).

**(Rides, Passengers) Pagination** re-using DataTables (Functionality Update)
* Instead of having the webpage freeze and drearily waiting ~7 sec at `Passengers Index` or ~25 sec at `Rides Index` (do notice the web browsers hard-coded a 30-second response timeout) on their first boot, users (`dispatcher`/`admin`) now have almost instantaneous feedback when they start a new logged-in session fresh.
* **Tips**: To make `export` **CSV/Excel** still pull for all valid queries (a.k.a. bypass hard-coded pagination limit 100), we decided to make a server-side rendering. However, as the query size goes big, the worst-case background process time would again be ~25 seconds, as of without pagination.
    * This will never time out, though, since the webpage functions as usual after the user triggers `export`. Nonetheless, it would be way better to switch to a Rails-side rendering.
    * **Print (PDF)** is not affected; it will only process up to 100 entries and is expected.
* See Issues [#261](https://github.com/cs169/lamorinda-spirit-van/issues/261) (forfeited; decided NOT to use `pagy` gem), [#287](https://github.com/cs169/lamorinda-spirit-van/issues/287), [#312](https://github.com/cs169/lamorinda-spirit-van/issues/312), [#319](https://github.com/cs169/lamorinda-spirit-van/issues/319); PRs [#284](https://github.com/cs169/lamorinda-spirit-van/pull/284), [#313](https://github.com/cs169/lamorinda-spirit-van/pull/313), [#321](https://github.com/cs169/lamorinda-spirit-van/pull/321).

**(Blazer) Reports** (Functionality Update)
* Admin has access to the `Blazer` gem and runs pre-coded `SQL` queries to download reports of various needs.
* This is separate from Ruby on Rails app development itself. For more info, see [[Report Guide|Spring-2026-Team-Report#Report Guide]]<!-- SOMEONE FILL THIS OUT PLZZZZZ -->.

### Features
**(Ride) Reorder Stops** (New Functionality)
* User can reorder stops (a.k.a. swap stop info) by clicking `↑` and `↓` arrows.
* See Issue [#218](https://github.com/cs169/lamorinda-spirit-van/issues/218), PR [#223](https://github.com/cs169/lamorinda-spirit-van/pull/223).

**(Ride) Selectively Add/Remove Stops** (Functionality Update)
* User can selectively `add/remove` stops by clicking individual `Add Stop`/`Delete Stop` buttons.
* See Issue [#218](https://github.com/cs169/lamorinda-spirit-van/issues/218), PR [#223](https://github.com/cs169/lamorinda-spirit-van/pull/223).

**(Driver) Clickable Links** of Phone Numbers and Addresses (Functionality Update)
* User can click the link to dial/navigate. We provide options of `Google Map`/`Apple Map` for drivers to choose from.
* See Issue [#219](https://github.com/cs169/lamorinda-spirit-van/issues/219), PR [#222](https://github.com/cs169/lamorinda-spirit-van/pull/222).

**(Shift) Notes - Save button Color and Size Change** (Functionality Update)
* We changed the `save button` to normal size, filled green.
* **Tips**: It would be better if it could `auto-save` users` inputs, since drivers might have to navigate away for info on other pages (on their mobile devices! That's why it becomes difficult for them to apply alternative techniques like opening new pages or so). Yet this functionality receives the least privilege.
* See Issue [#227](https://github.com/cs169/lamorinda-spirit-van/issues/227), PR [#255](https://github.com/cs169/lamorinda-spirit-van/pull/255).

**(Rides, Passengers) Button Layout** (Functionality Update)
* Instead of horizontally listing, we stack buttons vertically to save horizontal space. See more in discussion threads in PR.
* **Tips**: Consider an alternative design choice: instead of putting stacked buttons, we put an expandable button collector. Click to expand and see all 3 or 4 buttons.
* See PR [#266](https://github.com/cs169/lamorinda-spirit-van/pull/266).

**(Shift) Feedback Fields Optional Dropdown Suggestions** (New Functionality)
* User can type in fields for new entries or select from suggested entries (like `CC`).
* See Issue [#307](https://github.com/cs169/lamorinda-spirit-van/issues/307), PRs [#309](https://github.com/cs169/lamorinda-spirit-van/pull/309), [#310](https://github.com/cs169/lamorinda-spirit-van/pull/310).

**(Address) Adjust Address Model** to Include `Name` Field in Database Query Param (Functionality Update)
* User can now create multiple addresses with the same `zip`, `city`, `street`, different `names` (e.g., `(Lafey Cal Apt. 9) 123 Main St.` v.s. `(Lafey Cal Apt. 10) 123 Main St.`), which was unintuitively not possible before.
* See Issues [#285](https://github.com/cs169/lamorinda-spirit-van/issues/285), [#302](https://github.com/cs169/lamorinda-spirit-van/issues/302), PRs [#286](https://github.com/cs169/lamorinda-spirit-van/pull/286), [#305](https://github.com/cs169/lamorinda-spirit-van/pull/305).

**(Passenger) Add Property `Active`** to `Passenger` Model (New Functionality)
* Add `active` property to individual passengers for further extensions.
* **Tips**: Now `Passenger` model aligns up better with `Driver` model, do we really want a similar `active/inactive` split view for Passenger's Index page? Or, do we want a separate archive page? See more in the discussion thread in Issue [#264](https://github.com/cs169/lamorinda-spirit-van/issues/264).
* See Issue [#297](https://github.com/cs169/lamorinda-spirit-van/issues/297), PR [#303](https://github.com/cs169/lamorinda-spirit-van/pull/303).

**(Ride, Shift, ShiftTemplate) Make `Inactive` Drivers/Passengers Unqueryable/Unsearchable** (Functionality Update)
* Since lists got sooo looooong already, this functionality patch works as a solid workaround regarding archived passengers, as we were unable to sort out a proper solution regarding the `passengers archive page`. See more in the discussion thread in Issue [#264](https://github.com/cs169/lamorinda-spirit-van/issues/264).
* See Issues [#296](https://github.com/cs169/lamorinda-spirit-van/issues/296), [#298](https://github.com/cs169/lamorinda-spirit-van/issues/298), [#323](https://github.com/cs169/lamorinda-spirit-van/issues/323), PRs [#301](https://github.com/cs169/lamorinda-spirit-van/pull/301), [#317](https://github.com/cs169/lamorinda-spirit-van/pull/317), [#324](https://github.com/cs169/lamorinda-spirit-van/pull/324).

## Report Guide

### Most Important Reporting Rule: 
* All reports should only pull rides with the status code **Email sent**.

### Important Data Sources
* Typical report queries use these tables:
    * `rides`
    * `passengers`
    * `drivers`
    * `shifts`
    * `feedbacks`
    * `addresses`

### Core Reports Requested

**5310 Report**
* The 5310 report is a semiannual report. Most of the report is approved by the customer, but one main problem remains:
    * Service Hours: The needed data is not in the database. The `hours` column remains empty most of the time. The customer is thinking about either using the van drop-off time minus the van pick-up time (both are in the driver-written note) or adding up each trip's service time (in the driver-written note).

**Volunteer Hours Report**
* Please refer to [`@AlisaIsGodly`](https://github.com/AlisaIsGodly) for more info.

**CDBG Report**
* Please refer to [`@jliu6184`](https://github.com/jliu6184) for more info.

**Rides by City / Ride Type by Month**
* The customer approves the current report. Please refer to [`@jliu6184`](https://github.com/jliu6184) for more info.

**Trends**
* Please refer to [`@AlisaIsGodly`](https://github.com/AlisaIsGodly) for more info.

**Shuttle Report & Community Foundation Report**
* Both reports account for complimentary rides. The Foundation Report is more general, while the shuttle report specifically filters for shopping rides on Wednesdays. Two main problems remain:
    1. We can't generally identify if a ride is complimentary or not. Please talk to the customer to think of a solution. Consider adding new types for rides/new columns for the database.
    2. The cost column represents the fare that might have been collected if the rides were not complimentary. Currently, the information is missing because the fare amount is 0 for all complimentary rides. Talk to the customer to discuss where to collect and store the needed information.

## Future Work
See [[Remaining Issues]] Wiki Section.

## Advice and Notes to the Next Team
* Communicate with your customer in advance about academic holidays and stuff (like Spring Break).

_Last updated by [`@n1qqq`](https://github.com/n1qqq)_