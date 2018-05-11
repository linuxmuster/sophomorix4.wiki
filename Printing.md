# Printing with LaTeX

Printouts that should look pretty are created with LaTeX:

* latex -> dvips ->  ps2pdf (default)
* pdflatex

## LaTeX Templates

You find the templates here:

https://github.com/linuxmuster/sophomorix4/tree/bionic/sophomorix-samba/lang/latex/templates

And the description how they work there:

https://github.com/linuxmuster/sophomorix4/blob/bionic/sophomorix-samba/lang/latex/README.latextemplates

## Choosing between templates

Templates are chosen by the configured language

A WEBUI might be able to choose between different templates by using the following command:

`#  sophomorix-print --template  /abs/path/to_template`


