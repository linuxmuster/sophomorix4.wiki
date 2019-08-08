# Exports

for exports see here:

https://wiki.linuxmuster.net/archiv/dokumentation:sophomorix:schulverwaltungsprogramme

# Filters

Filters are executable scripts, that are used not only to copy an import file, but modify it.

A script usable in sophomorix must have the following properties:

* They are executable
* They can be called witha a path without whitespace on the server
* They accept an use 2 Parameters
  * Example: /path/to/script --opt1 <para1> ... SOURCE TARGET
    * SOURCE: absolut path of input file
    * TARGET: absolut path of output file

The filter is called instead of a copy command.