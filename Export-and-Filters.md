# Exports

for exports see here:

https://wiki.linuxmuster.net/archiv/dokumentation:sophomorix:schulverwaltungsprogramme

# Filters

Filters are executable scripts, that are used not only to copy an import file, but modify it.

A script usable in sophomorix must have the following properties:

* They are executable
* They can be called witha a path without whitespace on the server
* They accept and use 2 Parameters
  * Example: /path/to/script --opt1 <para1> ... SOURCE TARGET
    * SOURCE: absolut path of input file
    * TARGET: absolut path of output file

The filter is called instead of a copy command.

To use the Atlantis filter, that is included in sophomorix, do the following:

```INI
  [userfile.students.csv]
          FILTERSCRIPT=/usr/share/sophomorix/filter/atlantis-csv-listenauswahl.filter 2019/20
```
2019/20 is a parameter passed to the script.


