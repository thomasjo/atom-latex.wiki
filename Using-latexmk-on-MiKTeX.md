---
🚨 **NOTE**: Our support of MiKTeX's default builder, `texify`, is being deprecated in favor of `latexmk` 🚨 

---
To build LaTeX documents using `latexmk` with MiKTeX you will need to install both the `latexmk` MiKTeX package and a Perl interpreter. We recommend the following Perl distributions;
* [Strawberry Perl](http://strawberryperl.com/)
* [ActiveState Perl](http://www.activestate.com/activeperl/downloads)

First of all, download and install a Perl distribution. Then start the [MiKTeX Package Manager](http://docs.miktex.org/manual/pkgmgt.html), and install the `latexmk` package. 

In order for the package to build using `latexmk`, ensure that it is selected as the builder in the package settings. The Perl binaries also needs to be on the search path, which the installers should take care of automatically, but a system restart may be needed for the change to take effect.

![Package settings](https://www.evernote.com/shard/s1/sh/3a0c82c6-e2b3-4970-a857-2c02def78477/b95c382d04bde786/res/06090f27-53b9-461d-9199-fa23125c75c6/skitch.png)