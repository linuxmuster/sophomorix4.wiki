# Migration from linuxmuster.net 6.x

## STEP 1: Save data from old linuxmuster.net 6.x server

On the old server V6 do:

* Install `sophomorix-dump` from the babo repository:

  `# apt-get install sophomorix-dump`
  
  If you don't want to include the babo repository do:

  * Go to: `http://pkg.linuxmuster.net/babo/`
  * Download the latest `sophomorix-dump_u.v.w-z_all.deb` 
  * Install it with: `# dpkg -i sophomorix-dump_u.v.w-z_all.deb`

* Run the dump script:

  `# sophomorix-dump`

  This should run without errors. 

  The following ERROR can be ignored:

  `ERROR dumping: /root/sophomorix-dump/data/etc/sophomorix/user/mail/*`

  You find the dumped data in: 

  `/root/sophomorix-dump`

* Copy `/root/sophomorix-dump` (up to 15 MB) on the new LML7 Server.

* Clean up the old server, if you wish

  To remove the dumped date from the old server, delete:

  `rm -rf /root/sophomorix-dump`

  `rm -rf /root/sophomorix-dump-viewdumps`

  `rm -rf /root/sophomorix-dump.projects`

## STEP 2: Import the data on linuxmuster.net 7.x server

There are 2 scripts that help you with the import:

1. The script that does the job step by step:

   `sophomorix-vampire`

   See `sophomorix-vampire -h` for the options and steps

2. An example script, that does everything for a typical school:

    `sophomorix-vampire-example`


