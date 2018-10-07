# Filesystem Quota

* Filesystem quota are set on SMB shares by the samba command `smbcquotas` (smb client quotas).
* All values are Hard limits. The soft limit of the SMB share is 80% of the hard limit.
* The Value of the calculation is saved in the multivalue attribute `sophomorixQuota` with one entry for each SMB-share:
  `<sharename>:<value in MB>:<oldvalue in MB>:<status>:<comment>`

  * The `<oldvalue in MB>` and `<status>` are used for internal sophomorix calculation and display (performance issues). 
  * If `<status>` is a number, it shows to which value (in bytes) the quota was succesfully set (i.e. it should reflect the current Hardlimit on this share)

* The verbose calculation for a `<user>` can be seen with the command:

    `sophomorix-quota -iv -u <user>`
* The name of the SMB-share must exist in the network. It does NOT have to be a school share. It can be any other share with working quota, i.e. a NAS device.



# Cloud Quota

Cloud quota are automatically calculated by sophomorix in the attribute `sophomorixCloudQuotaCalculated`.

The calculation routine can be altered by `sophomorixRole` in `school.conf` as a percentage of the calculated Filesystem Quota of the users school. 

The syntax of `sophomorixCloudQuotaCalculated` is according to the requirements of `nextcloud` (`<quota in MB> MB`)

Example for school.conf:
```INI
[role.teacher]
 CLOUDQUOTA_PERCENTAGE=200
```
This results in doubling (200%) every teachers Filesystem quota of default-school(since it's configured in  school.conf) to be set in the attibute `sophomorixCloudQuotaCalculated`.



# Mail Quota

Each user has 2 Mailquota attributes:

1. `sophomorixMailQuota` (The individual override quota of a user and its comment, i.e. `200:smv membership`)
2. `sophomorixMailQuotaCalculated` (The calculation result in MB to be used by Dovecot)


The verbose calculation for a `<user>` can be seen with the command:

  `sophomorix-quota -iv -u <user>`

