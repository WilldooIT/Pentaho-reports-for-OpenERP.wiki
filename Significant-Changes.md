### Selection Sets as Default (May 2014)

A selection set can be nominated as the default to display for selected users, or for selected security groups.

User defaults take precedent of group defaults.  If more than one default is set for the user, then one will be chosen randomly.

### Functions added to Selection Sets (April 2014)

Default values for selection sets have been extended to allow for use of expressions and a limited number of functions.  This includes support of default values for multi-selection lists.  Additionally, other parameters can be referenced.

Selection functions currently available can be found on the wiki page [Parameter Set Selection Functions](https://github.com/WillowIT/Pentaho-reports-for-OpenERP/wiki/Parameter-Set-Selection-Functions)

Example defaults:
* `25` - a fixed integer value.
* `"Victoria"` - a fixed string value.
* `["Vic","Tas","NSW"]` - three string values for a multi-selection.
* `date_from` - the value of another parameter.
* `num_days * 7` - a numeric expression using another parameter.
* `"**" + prompt_heading + "..."` - a string expression using another parameter.
* `today()` - a date function.
* `date_from + date_offset(days=7)` - a date expression using another parameter and a function.
* `start_of_month() + date_offset(months=1) - date_offset(days=1)` - a date expression using multiple functions.

### Scheduler Support for Selection Sets (March 2014)

The report scheduler can run a report using a previously saved selection set.

### Report Email / Message Scheduler (March 2014)

Willow IT's report email and message scheduler has been tailored and integrated.

This module introduces the ability for reports to be run by the OpenERP scheduler.  The resulting reports can be emailed, messaged, or both to selected users.

### Report Selection Sets (March 2014)

Users with adequate security can now save report selections as a selection set.  All users can access those selection sets through a pull down.

When the user chooses to save report selections, the current selections on the screen are assumed to be the ones needing to be stored.  However, each parameter can be overridden from the presented wizard before saving the selection set.

### Multi Selection Parameter Support (March 2014)

Multi value selection lists are now supported.  These work on the report wizard screen as an OpenERP many2many widget.  The values are passed to the report as a list.

### Pentaho Version 5.0 (December 2013)

Tested with Pentaho version 5.0.

This allows for a handful of new reporting widgets and some other reporting improvements.  Most significantly, the OpenERP data sources are now bundled in to the report designer and do not need special installation.

### Parameter Query Variables (December 2013)

Pentaho prompted parameters have optionally worked with pull down lists of values provided by other queries.  Until now, those queries have not supported passed special variables.  This support has now been added so that parameter queries can now use:
* *ids*: the context ids when the report action is called.
* *user_id*: the id of the user running the report.
* *user_name*: the display name of the user running the report.
* *context_lang*: the language in effect when the report action is executed.
* *context_tz*: the timezone in effect when the report action is executed.

This allows for better restriction of selectable values depending on the user and context when the report prompting wizard is created.

### Improved Action Integration (November 2013)

Pentaho Report Actions now better integrated with standard OpenERP Report Actions.

Significantly, this enables easier switching of existing report actions (such as invoices or picking slips) to be Pentaho based reports.

The menu item "Pentaho Reports" has been removed from the OpenERP menus.  To view and maintain Pentaho Report Actions now, the **Settings/Technical/Low Level Objects/Actions/Reports** needs to be used.  Note that there is a filter which quickly allows display of Pentaho Report Actions.

### Version 7.0 Support (January 2013)

Refactored code and tested for compatibility with OpenERP version 7.0.