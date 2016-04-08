1. log on to Rhea and run setup_runtime.sh from the 2.4.1rc installation of UV-CDAT

2. run Python, make sure that I can write a file with cdms2, then quit

3. Run the following on my login node.  Note that output is in Lustre, that is essential:

`time climatology.py --outfile $CSC121/tmp/painter/rhea_test_XXX.nc --infiles /lustre/atlas1/cli115/scratch/gpotter/regridded_files/*.nc --seasons ALL --multiprocessing &`

4. get an interactive batch node, as follows:

`qsub -I -A cli115 -V -l nodes=1 -l walltime=1:00:00`

Also I ran

`ulimit -s unlimited`

because last year Charles said that it helps performance.  I don't know why, but I imagine that Python likes big stacks.

5. Run the same climatology.py line as above.


Here are timings from the first run, step #3:
  For all 1-month seasons on 0 , time is 689.287520885
  For all 3-month seasons on 0 , time is 650.404912949
  allseasons, season ANN, time is 144.241842985
  real    25m7.562s
  user    27m32.504s
  sys    148m38.055s

Here are timings from the second run, step #5:
  For all 1-month seasons on 0 , time is 186.146252871
  For all 3-month seasons on 0 , time is 104.367714882
  allseasons, season ANN, time is 93.7550928593
  real    6m52.115s
  user    27m11.218s
  sys    15m14.556s

Note that the "real" (elapsed wallclock) time for the first run is far more than the time measured by the script.  For the second run, it is only slightly more.  The times in an interactive batch shell also make more sense relative to the amount of data involved: about 11 GB for each one-month season, 6.6 for each 3-month season, and 9 GB for the annual season.