To specify the name of a model or observation when running diags use 

`name=model_id` or `name=obs_id` 

in the following example

`diags --package AMWG --set 5 --model path=$HOME/uvcmetrics_test_data/cam_output,climos=yes,name=model_id --obs path=$HOME/uvcmetrics_test_data/obs_atmos/,filter="f_contains('NCEP')",climos=yes,name=obs_id --outputdir $HOME/diagout/ --vars T --seasons ANN`

The name will appear on the graphic. Note there are no spaces permitted in the name.
