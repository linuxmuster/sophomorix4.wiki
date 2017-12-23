# SMB shares and their Type

You can get informations about smb shares with:

`sophomorix-school -i`

## The global SMB-Share of type `GLOBAL`

There must exist a SMB-Share that is global over all schools.

It's name is `linuxmuster-global`. The name `global` is forbidden, since `smb.conf` has already a built in section `[global]`

## The SMB-Shares of type `SCHOOL`

If a SMB-Share exists and the name of the share is configured as a school in `sophomorix.conf` it is of Type `SCHOOL`

## The SMB-Shares of type OTHER_SHARES

Other SMB-Shares that are not configured as a school are of type `OTHER_SHARE`


  
