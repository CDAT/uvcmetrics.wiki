To run the full suite of diagnostics test go into your directory used to build uvcdat and run 

`ctest -R diags_`

To run an individual test run

`ctest -R diags_test_03`

If it fails this does not provide much information. Instead run

`ctest -R diags_test_03 -V`

'ctest -R diags_test_03 -V -D Experimental'

'https://open.cdash.org/index.php?project=UV-CDAT&display=project'