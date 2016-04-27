When debug.py is activated, if there is an uncaught exception, the
diagnostics code will go to the Python debugger rather than quit.  I
find this very useful.

How is it activated?  First, the file has to be imported somewhere,
before the exception takes place.  I put an import statement in
reductions.py, and will sprinkle it around a few more files later, maybe
__init__.py files, before merging this into devel.  Second, if your
username is in a special "developers" list hard-coded in the file
debug.py, then it will be activated.  You can turn this off by setting
an environment variable PY_DEBUG_EXCEP to 'False'.  On the other hand,
if you're not in the list, you can activate it by setting the same
environment variable to 'True'.