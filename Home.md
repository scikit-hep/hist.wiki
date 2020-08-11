Welcome to the hist wiki!

Plans:

* Work on repr
    - 2d, 3d ... ✅
    - `_repr_html_`
    - Manual rebin (v2)
    - textwrapper cannot new a line
* Support 1D circular (repr) ✅
* Support 1D circular (plot, PR to mplhep)
* Drop fig from 1d, 2d plots
* Use mplhep for 1d, 2d plots core algorithm
    - Update mplhep for label instead of title (and/or temporary addition of .title)
    - Update uproot4 to set label instead of title
    - Mplhep plot at 90 degrees
* Use 1d, 2d plots in plot_pull, plot2d_full core (3-4 lines replaced with .plot)
* Look at replacing fitter with iMinuit - make optional if can't replace

Henry:
* Example of html repr
* PR mplhep: label
* PR mplhep: rotate
* PR mplhep: circular
* Try different fitter