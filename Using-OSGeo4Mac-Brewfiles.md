Included within the tap when doing `brew tap dakcarto/osgeo4mac` is the [**brewfiles** directory](https://github.com/dakcarto/homebrew-osgeo4mac/tree/master/brewfiles), which is located at `HOMEBREW_PREFIX/Library/Taps/dakcarto-osgeo4mac/brewfiles`. Brewfiles allow you to set up an entire toolset environment in Homebrew with only a couple of commands. This is especially useful if setting up an environment from scratch.

Brewfiles contain a listing of truncated commands, which will be appended to the base `brew` command, i.e. `brew <command>`, and line comments starting with `#`. They are run using the contributed `bundle` command:
```
brew bundle <path to brewfile>
```
Review the [usage information for `brew bundle`](https://github.com/mxcl/homebrew/blob/master/Library/Contributions/cmd/brew-bundle.rb).

## Steps for Running a Brewfile

 1. Read this entire page
 2. Open and review Brewfile
 3. Install `XQuartz`, if not installed.
 4. Decide which Python you are using (Mac or Homebrew)
 5. Install `pip`, if not installed.
 6. Install any Python modules noted in Brewfile
 7. Run `brew bundle <path to brewfile>`

## Before Running a Brewfile

**_Open the Brewfile, review the commands and the READ the comments._**

### X11

Some formula may fail to install if you do not have an X11 window server newer than that provided by Mac OS X. See the [Requirements section on Homebrew's wiki](https://github.com/mxcl/homebrew/wiki/Installation#requirements) about installing the latest XQuartz for your version of Mac OS X. Do this before running any Brewfiles.

### Python

Homebrew formulas usually allow the Python used to be either the default version for your Mac OS X or a Homebrew'd version. When brewing some formula a Python module may be required for the build process. However, Homebrew does not install modules for you, which will cause the execution of the Brewfile to stop at that point.

This means that before running a Brewfile, first decide whether you will be using the Mac OS X or Homebrew'd version of Python. (If you are going to use Homebrew's, install with `brew install python`.) Once you install a Homebrew version of Python it will override the use of Mac OS X's; ensure this is what you want, as reversing it will lead to broken installed packages.

Then, install any modules noted in the comments of the Brewfile. If you do not have [`pip` installed](http://www.pip-installer.org) (it is included with Homebrew's Python) please do so and install modules with:
```
pip install <module>
```

## Editing a Brewfile

One of the advantages of using a Brewfile is that you can define the options for a particular formula the way you want. Normally, when a dependent formula is defined in a parent formula, the dependent formula is built with the default options (unless specifically defined _with_ options in the parent). This means that the dependent may work fine with the parent formula, but is missing some options you may desire or may be needed by other packages you will be installing, which might require your to re-compile the dependent. Brewfiles offer you the flexibility to install the base packages with all the appropriate options to begin with.

If there are some extra options you want for packages, or whole sets of packages you don't want to install, just copy the Brewfile to another location on your filesystem and freely edit it. Editing it directly in the tap's directory is _not recommended_ and may cause a future `brew update` to fail for the tap.

If you find a better structure or setup for one of our Brewfiles, please [send us a pull request](https://github.com/dakcarto/homebrew-osgeo4mac/pulls).