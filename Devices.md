# Devices and their sophomorixRole

At the moment, the `sophomorixRole` for devices is used only for display purposes (show all printers, ...). 
Later it might be used for other purposes (remote screen access only to computers with the role `classroom-studentcomputer`, ...)

Every line in `<school.>devices.csv` leads to a device that is reflected by the following in AD:
* For every device: A dnsNode (and a dnsZone)
* If the `account_flag` (Field 10 in `<school.>devices.csv`) is set to `1`:
  * A computer Account (objectclass=computer) with the `sophomorixRole` `otherdevice`
  * If `sophomorixRole` (Field 15 in `<school.>devices.csv`) is set to a valid `sophomorixRole`, then this role ist used.

## sophomorixRole
* If the device is created by `sophomorix` with a computer account (objectclass=computer), then it has an AD attribute `sophomorixRole`.

Existing Roles:

| sophomorixRole            | Description                                      |
|---------------------------|--------------------------------------------------|
| otherdevice               | This is the default                              |
| staffcomputer             |  Computers in janitor rooms etc.                 |
| server                    | Its a server                                     |
| printer                   | Its a printer                                    |
| classroom-teachercomputer | Computer in a classroom for teachers             |
| classroom-studentcomputer | Computer in a classroom for students             |
| faculty-teachercomputer   | Computer in a faculty room (teacher access only) |




Proposed Roles:

| Rolle                | Beschreibung                          |   
|----------------------|---------------------------------------|                                                                       




# Creating a new Role