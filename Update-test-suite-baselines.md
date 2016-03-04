Currently the test suite is ran off of UV-CDAT repo

Assumptions:
${UVCDAT_BUILD_DIR} : directory where you run cmake/make to build uvcdat

```
cd ${UVCDAT_BUILD_DIR}
ctest -R diags_test -VV -D Experimental | tee ctest_log.txt
```
go to: https://open.cdash.org/index.php?project=UV-CDAT&display=project

**LOOK AT THE ERRORS** (picture differences or netcdf files differences in this context) and make appropriate repairs to the source code.

Making changes to the baseline is not be done without forethought!
At this stage it is a judgement call based only on the quality of the graphic. Simple questions should be asked.
Does the image of the data look essentially the same? Or if the image should change does it meet expectations?
Is it only the labels or the position of the graph that changed?

**IF** you think the new baselines are better (or just some of them) run:
```
python update_metrics_baselines.py -l ctest_log.txt -c
```

The `-c` is to confirm before overwriting files

full list of options:

```
python update_metrics_baselines.py --help
usage: update_metrics_baselines.py [-h] -l LOG_FILE [-d] [-V {0,1}] [-m] [-c]

Update metrics baselines

optional arguments:
  -h, --help            show this help message and exit
  -l LOG_FILE, --log_file LOG_FILE
                        ctest log file
  -d, --dryrun          Test only does not touch any file
  -V {0,1}, --verbosity_level {0,1}
                        Verbosity level
  -m, --move            move file into baselines, not just copy them
  -c, --confirm         confirm before touching files
```

Then you need to push the new baselines
```
cd ${UVCDAT_BUILD_DIR}/uvcdat-testdata
git checkout -b my_new_branch_name
git commit "better baselines"
git push
```

Go to: https://github.com/UV-CDAT/uvcdat-testdata
Create a pull request and reference this PR in your uvcmetrics PR

