The most common purpose of these derived variables is to solve simple problems where models and observations have trivial differences.  For example you can use this feature for renaming variables, applying masks, adding two variables to get another, etc..  The simplest example is a model file where a variable is called XXX but in an obs 
file it's called XXX_OCN.  In this case create

`'XXX_OCN':[derived_var(vid='XXX_OCN', inputs=['XXX'], outputs=['XXX_OCN'], func=(lambda x: x))  ],`

The lambda function leaves the variable unchanged. When running diags use --vars XXX_OCN.

A common but more complicated example is where a model variable may be computed globally but the obs
variable is over the ocean only. Specifically, suppose the obs file contains the variable XXX_OCEAN
which represents the variable over the ocean only. Also, suppose the model has the variable
XXX which is global.  Then there needs to be a new model variable that masks out everything but
the ocean.  In this example there needs to be a model variable OCNFRAC, which is commonly available in the model
file. Note LANDFRAC is also available for the land fraction. The user specifies --vars XXX_OCN
on the command line. There are 2 derived variables that are relevant. 

`'XXX_OCN':[`

`derived_var(vid='XXX', inputs=['XXX_OCEAN'], outputs=['XXX_OCN'], func=(lambda x: x)) ), `

`derived_var( vid='XXX_OCN', inputs=['XXX', 'OCNFRAC'], outputs=['XXX_OCN'],
           func=(lambda x, y: simple_vars.ocean_only(x,y) ) ) `

`]`
           
The metrics system has to choose a way to get the values of a variable.  In this example, it can choose among the following three options.  It always looks in a particular order, and chooses the first one which works.
1. If the variable is in the file, it is used and the derived variable definitions are unused. In the above example, 
XXX_OCN is not in the file.  Alternatively, if the user specified --vars XXX_OCEAN, then the data in the
file would be used. 
2. Next, the first entry in the list is used if its inputs are available. In the example XXX_OCEAN is in the file, then it is used with the name XXX_OCN.  The rest of the list is ignored.
3. Next, the next entry in the list is used - again, provided its inputs are available.  In the example, if the file contains XXX and OCNFRAC, then they are passed to simple_vars.ocean_only, which returns a variable named XXX_OCN with the ocean masked.