The default MiKTeX builder of `texify` is being deprecated in atom-latex in favor of `latexmk`

In order to use `latexmk` you will need to install both `latexmk` and a Perl interpreter. There are two primary Windows Perl implementations:
* [Strawberry Perl](http://strawberryperl.com/)
* [ActiveState Perl](http://www.activestate.com/activeperl/downloads)

First, download one of Perl implementations and run the setup program after download to install the interpreter. After Perl has been installed start the [MiKTeX Package Manager](http://docs.miktex.org/manual/pkgmgt.html) and search for `latexmk` and install the package. 

In order for atom-latex to use `latexmk` it needs to selected as the builder in the settings page. Perl also needs to be in the search path. The Perl installers should do this automatically, but a system restart may be needed for the change to take effect.