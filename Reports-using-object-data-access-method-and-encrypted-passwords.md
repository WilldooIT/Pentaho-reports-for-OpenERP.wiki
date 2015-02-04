## Pre Odoo version 8:

**Be aware** if you install the module to encrypt user passwords (base_crypt - DB Password Encryption) then reports that use the object data assess method will not work as the Pentaho report engine will attempt to login to OpenERP using the encrypted password. In the future we will provide an optional alternate username/password in these situations.

## Odoo version 8:

Encrypted passwords now supported by object report.