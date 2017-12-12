# External Mailservers

In AD you can make settings that affect mailquota, mailing list and mail aliases, ...

These settings can be used to configure a remote server

## mailman

to setup a mailman maillist server I need your help what has to be configured.

## Belwue

### Belwue Overview

This is a Mail Provider used by a lot of schools in Germany, Baden-Württemberg.

They use the software CommuniGate Pro Server and give you a mail domain and an administrative account to manage mail.

Theres only a Web Interface available at Belwue, no command line tools. 

### Belwue Setup

1) Configure your school in   `/etc/linuxmuster/sophomorix/<school>/<school>.school.conf` to use belwue with the entry:

[school]

    MAILTYPE = belwue

This will search for a file `/etc/linuxmuster/sophomorix/<school>/<school>.belwue.conf`

2) Use /usr `<school>.belwue.conf`
