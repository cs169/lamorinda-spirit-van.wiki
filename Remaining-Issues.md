# Remaining Issues - Ordered by Priority

## ‼️High Priority

### [bug]

📝Description:

✅Suggestion:

🗣️Comment:

***

### [bug]

📝Description:

✅Suggestion:

🗣️Comment:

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

### [feature]

📝Description:

✅Suggestion:

🗣️Comment: 