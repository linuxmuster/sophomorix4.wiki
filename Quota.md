# Filesystem Quota

Filesystem quota can be set on SMB shares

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