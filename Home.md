Welcome to the hist wiki!

Plans:

* Work on repr
    - `_repr_html_`
    - Manual rebin (v2)
* Support 1D circular (plot, PR to mplhep)
* Drop fig from 1d, 2d plots
* Use mplhep for 1d, 2d plots core algorithm
    - Update mplhep for label instead of title (and/or temporary addition of .title)
    - Update uproot4 to set label instead of title
    - Mplhep plot at 90 degrees
* Use 1d, 2d plots in plot_pull, plot2d_full core (3-4 lines replaced with .plot)
* Add change log and create a new notebook -- "what's new in hist"

Henry:

* Example of html repr
* PR mplhep: label
* PR mplhep: rotate
* PR mplhep: circular
* Try different fitter

Docs:

* Move plotting to it's own page
* Transforms, etc. from boost-histogram
* Development: can be in `.github/CONTRIBUTING.md`, and linked into docs
* Add API