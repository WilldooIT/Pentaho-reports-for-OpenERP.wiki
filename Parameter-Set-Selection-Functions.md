# Functions Available
The following are a list of currently available functions for use in report selections.

* `current_user()` returns _**integer**_ - The user id of the user running the report.
* `now()` returns _**datetime**_ - The localised date and time based on the user's timezone.
* `today()` returns _**date**_ - The localised date base on the user's timezone.
* `start_of_month()` returns _**date**_ - The first day of the current month.
* `start_of_year()` returns _**date**_ - The first day of the current year.
* `last_dow(_string_)` returns _**date**_ - The last day that matches the passed day value.  The day value can be the name of the day in full, or abbreviated, or an integer with **0** representing Monday.
* `next_dow(_string_)` returns _**date**_ - The next day that matches the passed day value.  The day value can be the name of the day in full, or abbreviated, or an integer with **0** representing Monday.
* `date_offset(v=_integer_)` returns _**timedelta**_ - A time/date offset that is useful in date expressions. **v** can be **years**; **months**; **weeks**; **days**; **hours**; **minutes**; **seconds**; **microseconds**.

# Example Defaults
Some examples of default values for parameter sets:
* `25` - a fixed integer value.
* `"Victoria"` - a fixed string value.
* `["Vic","Tas","NSW"]` - three string values for a multi-selection.
* `date_from` - the value of another parameter.
* `num_days * 7` - a numeric expression using another parameter.
* `"**" + prompt_heading + "..."` - a string expression using another parameter.
* `today()` - a date function.
* `date_from + date_offset(days=7)` - a date expression using another parameter and a function.
* `start_of_month() + date_offset(months=1) - date_offset(days=1)` - a date expression using multiple functions.
* `next_dow("friday") + date_offset(days=7)` - a date expression using multiple functions.