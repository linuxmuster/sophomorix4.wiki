# Devices and their sophomorixRole

Every line in `<school.>devices.csv` leads to a device that is reflected by the following in AD:
* For every device: A dnsNode (and a dnsZone)
* If the `account_flag` (Field 10 in `<school.>devices.csv`) is set to `1`:
  * A computer Account (objectclass=computer) with the `sophomorixRole` `otherdevice`
  * If `sophomorixRole` (Field 15 in `<school.>devices.csv`) is set to a valid `sophomorixRole`, then this role ist used.

## sophomorixRole
* If the device is created by `sophomorix` with an computer account (objectclass=computer), then it has an AD attribute `sophomorixRole`.

Existing Roles:

| sophomorixRole       | Description                                    |
|----------------------|------------------------------------------------|
| otherdevice          | This is the default                            |
| computer ???         | The windows account ($account) ???             |
| server               | Its a server                                   |
| printer              | Its a printer                                  |


Proposed Roles:

| Rolle                | Beschreibung                          |   
|----------------------|---------------------------------------|                                                                       




# Creating a new Role