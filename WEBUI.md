# WEBUI and other interfaces

Design goals to show parts (modules) of WEBUI:

* to show a module, everything must be correctly configured (otherwise don't show the module)
* what modules to show by default is configured in a configuration file managed by the *.deb-package of WEBUI
* The design is open for other interfaces by using the same code and attributes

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
