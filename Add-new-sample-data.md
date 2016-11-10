Adding new sample data comes with a warning. If it is too large there will be a problem downloading the data.  In particular, on Travis's system used for running ctest there may be a timeout and a corresponding failure. To add new sample data so that it can be accessed by anyone who downloads uvcmetrics, put the files in a directory (such as `newdir`) on pcmdi6 or whatever server hosts the uvcdat website. Copy this directory in:

`/var/www/cdat/sample_data/uvcmetrics`

Note it might be a different directory depending on the version of uvcmetrics. Get a list of hashs and file names by running 

`md5sum newdir/* `

Cut and paste this into `uvcmetrics/test/data/md5s.txt`. Then push the branch. On the next merge into master the changes will get included.
