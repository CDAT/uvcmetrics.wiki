In amwg.py is a variable amwg_plot_spec.standard_variables. It's a dictionary. Each entry defines a way to compute a variable from other variables. There is an associated class method stdvar2var, and they are both used in plot set 5. This amounts to a system for adding user-defined diagnostics, for handling the case where model and obs use different names for the same thing, etc.

This feature should be supported by all plot sets, land as well as atmosphere.

Resolution of this issue would be a side effect of a bigger job: re-working of the plot sets (amwg_plot_spec and derived classes) to make them simpler and minimize code duplication.

I just wrote up this issue because @chaosphere2112 needs it for testing, but really everyone needs this.

