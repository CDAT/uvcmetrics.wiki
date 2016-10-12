Adding new sample data comes with a warning. If it is too large there will be a problem downloading the data.  In particular, on Travis's system used for running ctest there may be a timeout and a corresponding failure. To add new sample data so that it can be accessed by anyone who downloads uvcmetrics, put the files in a directory (such as `newdir`) on aims4 and put the directory in:

`/var/www/cdat/sample_data/uvcmetrics`

Run 

`md5sum newdir/* `

to get a list of identifiers and file names. Cut and paste this into md5s.txt.
add their md5sum in git/uvcmetrics test/data/md5s.txt

md5sum obs_data_5.6/ERS_SON_climo.nc
