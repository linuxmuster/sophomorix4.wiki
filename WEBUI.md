# WEBUI and other interfaces

## The default interface WEBUI

sophomorix is prepared to update certain attributes for the default interface WEBUI:

* `sophomorixWebuiDashboard` (singleValue): to save gui settings (This is a large text file)
* `sophomorixWebuiPermissions` (multiValue)
  * This is the override attribute of the user (usually empty)
  * to be set ba: sophomorix-user
`sophomorixWebuiPermissionsCalculated` (multiValue):
  * This attribute is used by WEBUI to display or hide certain modules

`sophomorixWebuiPermissionsCalculated` is calculated for each user as follows:

  *
