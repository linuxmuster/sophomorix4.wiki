# Printing with LaTeX

Printouts that should look pretty are created with LaTeX:

* latex -> dvips ->  ps2pdf (default)
* pdflatex

## Create Welcome A4 printouts for new teachers

  * `sophomorix-print --one-per-page -u <login> --caller-copy <user_that_receives_pdf>`
    * `<login>` is the new teacher
    * `<user_that_receives_pdf>` is most likely you, that want the pdf
      * You find the pdf in your HOME under the folder sophomorix-print-data
  * You can configure your prints with the PRINT parameters in `school.conf` 
    * See: https://github.com/linuxmuster/sophomorix4/blob/bionic/sophomorix-samba/config-devel/master/school.conf.master

## LaTeX Templates

You find the templates here:

https://github.com/linuxmuster/sophomorix4/tree/bionic/sophomorix-samba/lang/latex/templates

And the description how they work there:

https://github.com/linuxmuster/sophomorix4/blob/bionic/sophomorix-samba/lang/latex/README.latextemplates

## Choosing between templates

Templates are chosen by the configured language

A WEBUI might be able to choose between different templates by using the following command:

`#  sophomorix-print --template  /abs/path/to_template`


