Auteur supports several launch options, or command line arguments, which allow for automation and usage on lower-spec computers.

# -compilepath [fulldirectorypath]
This allows you to set the directory the tool is examining, which otherwise defaults to the installed directory.
You can use it like so:

`-compilepath C:\MyAwesomeProject\`

Path formatting will depend on your platform, and you may need to adjust the path to account for that.

# -authorname [myname]
This allows you to set an author name, typically used to create an author (.ATR) file under your name. Usage is as following:

`-authorname Steve`

# -compilecredits
This option takes no arguments and just causes the program to compile a credits.txt in the chosen directory. It should be added last, to be sure it uses a path you've specified earlier on.

# -compileauthor
This option takes no arguments and just causes the program to compile an author.atr of the chosen directory. It should be added last, to be sure it uses a path you've specified earlier on.