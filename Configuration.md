# Configuration file syntax
* All configuration are in samba style (*.ini) syntax.
* They contain sections
* If the sections contains a dot, the part before a dot creates a subsection.
* Comments are allowed and are denoted with `#`
 
Example:
```INI
  [userfile.students.csv]
          ENCODING=UTF8
          SURNAME_CHARS=6 # number of characters of the surname of the user
```
Sets the Value of key `ENCODING` in section `userfile`, subsection `students.csv` to `UTF8`

# Configuration

## Global Configuration
see the example here :

[sophomorix.ini](https://github.com/linuxmuster/sophomorix4/blob/xenial/sophomorix-samba/config-template/sophomorix.conf.template.ini)


## School Configuration

see the example here :

[school.ini](https://github.com/linuxmuster/sophomorix4/blob/xenial/sophomorix-samba/config-template/school.conf.template.ini)


