# Configuration file syntax
* All configuration are in samba style (*.ini) syntax.
* They contain sections in square brackets: `[section]`
* If the sections contains a dot, the part before a dot creates a subsection:
  
  `[userfile.students.csv]` is section `userfile` with subsection `students.csv`
* Comments are allowed and are denoted with `#`
* Each key (like `SURNAME_CHARS` below) can be stated only once so:
   
  A List of values is written comma separated after the key
  
  `LIST=bsz,abc,test`

  Key Value pairs are written comma separated with the equal sign.

  `KEY_VALUE=key1=value1,key2=value2` 

See the following example:
```INI
  [userfile.students.csv]
          ENCODING=UTF8
          SURNAME_CHARS=6 # number of characters of the surname of the user
          LIST=bsz,abc,test # Lists use one Key ans comma separated entries
          KEY_VALUE=key1=value1,key2=value2 # This are Key/Value pairs
```
The `ENCODING`-line sets the Value of key `ENCODING` in section `userfile`, subsection `students.csv` to `UTF8`


# Configuration

## Global Configuration
see the example here :

[sophomorix.ini](https://github.com/linuxmuster/sophomorix4/blob/xenial/sophomorix-samba/config-template/sophomorix.conf.template.ini)


## School Configuration

see the example here :

[school.ini](https://github.com/linuxmuster/sophomorix4/blob/xenial/sophomorix-samba/config-template/school.conf.template.ini)


