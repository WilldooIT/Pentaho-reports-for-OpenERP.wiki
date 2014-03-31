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