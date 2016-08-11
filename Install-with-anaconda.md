## OS Specific Requirements
  * Mac
    * see: https://github.com/UV-CDAT/uvcdat/wiki/Install-on-Mac-OS-X

## All Platforms System Requirements

  * [Anaconda](https://www.continuum.io/)
  * Make sure anaconda is in your PATH (assuming ananconda is installed in ${HOME}/anaconda
      * `export PATH=${HOME}/anaconda/bin:${PATH}` # for [ba]sh
      * `setenv PATH ${HOME}/anaconda/bin:${PATH}` # for [t]csh
  * Make sure you have no left over from an old UV-CDAT in your `PATH`/`PYTHONPATH`,`LD_LIBRARY_PATH` etc...

## Bypassing firewalls

  * If your institution has tight ssl certificate/security issues try:
      * `conda config --set ssl_verify False`
      * `binstar config --set verify_ssl False` # it's not a typo ssl and verify are reversed

## Installing

  * `conda install uvcmetrics -c uvcdat -c uvcdat/label/nightly`

