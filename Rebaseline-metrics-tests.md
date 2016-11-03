From the commandline run

`ctest -VV -D Experimental | tee ctest_log.txt`

Once complete run 

`update_metrics_baselines -l ctest_log.txt`