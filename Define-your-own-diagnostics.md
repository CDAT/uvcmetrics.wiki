If you want a diagnostic variable in UV-CDAT Diagnostics, but it isn't there, then you can define it yourself.  That means that you name it, provide a function to compute it, and so forth.   You provide the variable definition to the UV-CDAT diagnostics at runtime.  Then diagnostics can compute it from data (e.g. ACME output or obs files) and plot it, exactly as if it were an internally defined variable.  This capability has been released and lightly tested.

### Step-by-step guide

* Put your definitions into a Python module, i.e. a file with a name like 'mymod.py'.  You can have more than one of them, but all must be in your PYTHONPATH.

* The file must look like the following:

>       from metrics.computation.plotspec import derived_var
>       from mymodule import myfunction, myotherfunction
>       derived_variables = {
>          'MYVAR':[derived_var(vid='MYVAR', inputs=['T','RELHUM'], outputs=['MYVAR'],func=myfunction )],
>          'MYOTHERVAR':[derived_var(vid='MYOTHERVAR', inputs=['MYVAR','ALBEDO'], outputs=['MYOTHERVAR'], 
>                       func=myotherfunction )]
>          }

* The functions  (here named myfunction and myotherfunction) which actually compute the variable, would normally be in another Python module; i.e. another file also in your PYTHONPATH.  They can be almost anything internally.  But their input parameters should be the variables named in the derived_variables dictionary, no more and no less.  Each should have a return value which is the variable named in the derived_variables definition.

* Make your file available to the diagnostics system by including an option "--uservars mymod" in your diags.py command line (this feature has not been tested with metadiags).

* All "variables" are instances of the TransientVariable class of cdms2, a part of UV-CDAT.  Therefore they are Numpy arrays.  Generally you can treat them as any other Numpy array; but they have additional features useful for climate calculations.  The diagnostics package will create the input variables for you, if possible.  You will have to create the output variable, but that is often as simple as "outvar = invar1 + invar2" followed by a couple of bookkeeping jobs: set the units and long_name attributes.  There are convenience functions (such as aplusb(invar1,invar2) in this example) to make those jobs easier, and ensure that the inputs have compatible units.  For examples, see the files in https://github.com/UV-CDAT/uvcmetrics/tree/master/src/python/packages/amwg/derivations, especially simple_vars.py.