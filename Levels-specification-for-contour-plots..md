The levels must be a comma delimited list of numbers with NO spaces. From the command line run

` diags.py --model path=$HOME/uvcmetrics_test_data/cam35_data/,climos=yes --obs path=$HOME/uvcmetrics_test_data/obs_data/,filter='f_startswith("NCEP")',climos=yes --outputdir $HOME/Documents/Climatology/ClimateData/diagout/ --package AMWG --sets 8 --seasons ANN --plots yes --vars T --levels 208.0,212.0,216.0,220.0,224.0,228.0,232.0,236.0,240.0,244.0,248.0,252.0,256.0,260.0,264.0` 

alternatively, if the file LEVELS contains

`208.0,212.0,216.0,220.0,224.0,228.0,232.0,236.0,240.0,244.0,248.0,252.0,256.0,260.0,264.0`

run

`diags.py --model path=$HOME/uvcmetrics_test_data/cam35_data/,climos=yes --obs path=$HOME/uvcmetrics_test_data/obs_data/,filter='f_startswith("NCEP")',climos=yes --outputdir $HOME/Documents/Climatology/ClimateData/diagout/ --package AMWG --sets 8 --seasons ANN --plots yes --vars T --levels LEVELS`

Recommended use is not to specify levels initially. Let the application compute them. Then adjust them as you see fit.


