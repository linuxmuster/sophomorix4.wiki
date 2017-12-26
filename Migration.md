# Migration from linuxmuster.net 6.x

## Save data from old linuxmuster.net 6.x server.

* Install from the babo repository:

   `# apt-get install sophomorix-dump`

*  Run the dump script:

  `sophomorix-dump`

This should run without errors. 

The following ERROR can be ignored:

`ERROR dumping: /root/sophomorix-dump/data/etc/sophomorix/user/mail/*`

The dumped data ist in 

`/root/sophomorix-dump`

Copy this directory (up to 15 MB) on the new LML7 Server.

To remove the dumped date from the old server, delete:

`rm -rf /root/sophomorix-dump`

`rm -rf /root/sophomorix-dump-viewdumps`

`rm -rf /root/sophomorix-dump.projects`