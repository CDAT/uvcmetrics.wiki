To run the full suite of diagnostics test go into your directory used to build uvcmetrics.  This directory contains files such as CMakeLists.txt.  The first time, run

`cmake .`

The next time you run the tests, you won't have to run cmake, unless the tests have changed.
Next run 

`ctest -R diags_`

To run an individual test run

`ctest -R diags_test_03`

If it fails this does not provide much information. Instead run

`ctest -R diags_test_03 -V`

Occasionally there is enough info to troubleshoot the issue and fix it. If the info is insufficient run

`ctest -R diags_test_03 -V -D Experimental`

This will give lots of output.  When it completes go to

'https://open.cdash.org/index.php?project=UV-CDAT&display=project'

Bookmark this page. It will display the `Experimental` runs and your failure should be listed in the `test` column.
Click on the the number in the red box. Next click on `Failed` in the red box. You will go to a page that displays the graphical images being compared in the test. This is an interactive display and if you move the cursor left to right over the image it will display part of each image.  This gives you a means to compare them and see what's going on.