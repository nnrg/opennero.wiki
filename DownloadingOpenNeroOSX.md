**Note:** This binary has been tested on Mac OS X 10.0.3 (Yosemite), although it may work with earlier versions

# Mac OS X #

## Download a Binary ##

  * [OpenNERO from 2015-8-39 compiled for Mac OS X 10.6 or higher (i386)](https://github.com/nnrg/opennero/releases/download/release-2015-08-30/OpenNERO.app.zip)

## Install Required Software ##

Installation of required software can be simplified by [Homebrew](http://brew.sh/) with the following formulae

```
wxpython
boost-python
```

Python is usually already installed on Mac OS X. To check if you have a suitable version of Python and wxPython installed, start Terminal, and type in `python`.

If you get a python `>>>` prompt, check to see if you have wxPython by typing in:
```
import wx
```
If everything is working correctly, you should not see any errors when doing this. If you do get errors, go to the [wxpython site](http://www.wxpython.org/download.php) and get the wx version that matches your python version and install it. Then start python and import wx again.

On 64-bit versions of Mac OS X, you may also need to tell Python to run in 32-bit mode by default (from Terminal):
```
defaults write com.apple.versioner.python Prefer-32-Bit -bool yes
```
