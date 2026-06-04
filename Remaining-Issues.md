# Remaining Issues - Ordered by Priority

## ‼️High Priority

### [bug] Several Columns in `Rides` and `Passengers` Index Pages are not Searchable

📝Description

* It happens after applying `datatable` pagination. 

* Most columns are affected.

* Columns properly functioning (not comprehensive) - Check those for expected behaviors:
    * `Last Name`
    * `First Name`
    * (Rides)`date`
    * (Rides)`Driver(s)`
    * (Rides)`Van(s)`
    * (Rides)`Status`
    * (Passengers)`Phone`
    * (Passengers)`Alternative Phone`
    * (Passengers)`Requested Newsletter`

✅Suggestion

* Test which columns are affected first; Then fix one. Then fix all.

🗣️Comment

* Former logic (before applying pagination) fails since some data DNE till render time.

* Some columns are **not orderable** as a result as well. Should it be fixed if applicable, though their usage are less common (say, usually folks order by date and search anything else, rather than order by something like van number - just type the number and search!).

***

### [enhancement] Export/Download `Excel`/`CSV` Compatibility

📝Description

* Before applying `datatable` pagination, `Passengers` Index page takes up to 7 sec, and `Rides` Index page takes up to 20+ sec to load. Webpages froze as data are being processed. But back then, data export takes less than 1 sec.

* After pagination, both `Passengers` and `Rides` Index pages takes 1 sec to load. But we have to rewrite the export logic to not export data paginated-only but globally (upon query conditions).

✅Suggestion

* Currently, we use **server-side** rendering. As user clicks the 2 buttons, server does some background work, whereas the webpage does not freeze; meanwhile, users can even send requests to modify the database. After up to 20+ sec, a download task would be created, and finishes immediately.

* An ultimate(?) solution would be to use **rails-side** rendering instead.

🗣️Comment

* You may add some small improvements like dim-out the button or flash a notice to notify users that they triggered the download action. This should be helpful both before and after your switch to **rails-side** rendering.

***

## ⚠️Medium Priority

### [validation] Invalid Dates / Times Cleaning

📝Description

* Current app contains unreasonable `date` / `time` strings, like `year 20269`.

✅Suggestion

* From Prof. Armando Fox:

    * change the validations on inputting dates so that at the time of input, it is validated as a valid datetime. Note that you don't necessarily need to use dropdowns to enter the date - people can still enter it by hand as a string, as long as it is unambiguously parsable. It will still be stored as a string in the usual way for now.

    * create a code path that brings up a list of all rides that have at least 1 **_invalid_** date time, to give the opportunity to fix it. The idea is that you can do it a few at a time. Combined with the input validation, eventually all dates will be strings that are valid and parsable.

    * create a **feature-flag-protected code path** that affects each place that time field is referenced. If the feature flag is on, the value is referenced from the new datetime-typed column; if off, it uses existing code. This would apply both to input dates being stored in the new column and displayed dates being read from the new column.

    * when the `invalid dates` report shows zero rides with invalid dates, run a migration that adds a datetime-typed DB column, converts all `date` / `time` strings and re-stores them in the table into that new datetime column. Then immediately turn on the feature flag.

    * once things are looking good, remove the **old (feature-flagged) code path** entirely.

    * and run a migration to delete the old string-valued date attribute of the `rides table`.

🗣️Comment 

* (Armando) It's a multipart migration and so could be the subject of an epic with sub-issues.  I'm assuming the only place this happens is the rides table, but if not, just replace `rides table` with the correct table name(s) in my description.

* This would make a good **epic** to add to the working copy of the repo.


***

## ☕️Low Priority

### [feature] Add Animation or Flash Notice when Swapping/Removing Stops

📝Description

✅Suggestion

🗣️Comment

***

### [codebase] Refactor `datatable` Pagination Logic

📝Description

* In `rides_controller.rb` and `passengers_controller.rb`, pagination logic should be factored out.

✅Suggestion

* Factor into `helper`, or create new files.

🗣️Comment

***

### [codebase] Refactor `shift` and `shift template` Code

📝Description

* Align `before` and different route handling logic with those in `Rides`, `Passengers`, and else.

✅Suggestion

🗣️Comment