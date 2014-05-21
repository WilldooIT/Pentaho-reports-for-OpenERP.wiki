The following are a list of currently available functions for use in report selections.

* `now()` returns _**datetime**_ - The localised date and time based on the user's timezone.
* `today()` returns _**date**_ - The localised date base on the user's timezone.
* `start_of_month()` returns _**date**_ - The first day of the current month.
* `start_of_year()` returns _**date**_ - The first day of the current year.
* `last_dow(_string_)` returns _**date**_ - The last day that matches the passed day value.  The day value can be the name of the day in full, or abbreviated, or an integer with **0** representing Monday.
* `next_dow(_string_)` returns _**date**_ - The next day that matches the passed day value.  The day value can be the name of the day in full, or abbreviated, or an integer with **0** representing Monday.
* `date_offset(v=_integer_)` returns _**timedelta**_ - A time/date offset that is useful in date expressions. **v** can be **years**; **months**; **weeks**; **days**; **hours**; **minutes**; **seconds**; **microseconds**.
