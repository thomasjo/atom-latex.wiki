# Supported options

## alwaysOpenResultInAtom
**Default**: `false`

Set this to `true` to always open build results in Atom using the [pdf-view](https://atom.io/packages/pdf-view) package.

## builder
**Default**: `latexmk` — **Supported**: `latexmk`, `texify`

Allows you to specify which tool to use to build your TeX files. Use the `texify` builder if you're using MiKTeX and don't have a valid Perl installation.

## cleanExtensions
**Default**: `.aux, .bbl, .blg, .fdb_latexmk, .fls, .lof, .log, .lol, .lot, .nav .out, .pdf, .snm, .synctex.gz, .toc`

The list of file extensions to use when the `latex:clean` command is invoked. Cleaning is based on appending the configured list of extensions to the associated root TeX file of the active editor.

## customEngine
**Default**: (blank)

## enableShellEscape
**Default**: `false`

Enables the *shell escape* or `\write18{}` functionality which enables TeX executables to spawn processes for e.g. `gnuplot`, `pygmentize`, and so forth, during execution.

See http://wiki.contextgarden.net/Write18 for more details.

## engine
**Default**: `pdflatex` — **Supported**: `pdflatex`, `lualatex`, `xelatex`.

Specifies which typesetting engine to use during building. Currently only supported when using `latexmk`.

## moveResultToSourceDirectory
**Default**: `true`

Ensures that the output file produced by a successful build is stored together with the TeX document that produced it. Only useful if you're using the `outputDirectory` configuration option, since setting this option to `true` moves the resulting PDF file from the output directory to the parent directory of the file that was built. 

## openResultAfterBuild
**Default**: `true`

Controls whether to automatically open the resulting PDF after a successful build.

## openResultInBackground
**Default**: `true`

Specifies whether Atom should retain focus when opening the PDF file.

## outputDirectory
**Default**: (blank)

All files generated during a build will be redirected here. Leave blank if you want the build output to be stored in the same directory as the TeX document.

## skimPath
**Default**: `/Applications/Skim.app`

Full application path to Skim (OS X).

## sumatraPath
**Default**: `C:\Program Files (x86)\SumatraPDF\SumatraPDF.exe`

Full application path to SumatraPDF (Windows).

## viewerPath
**Default**: (blank)

Full application path to your custom PDF viewer. Overrides Skim and SumatraPDF options.
Does not support synchronization functionality.

## texPath
**Default**: (blank)

The full path to your TeX distribution's bin directory. Supports $PATH substitution.

If left blank the assumption is that your TeX distribution's binaries are installed in either

 * `/usr/texbin`,
 * `/Library/TeX/texbin`,
 * `%SystemDrive%\texlive\2015\bin\win32`,
 * `%SystemDrive%\texlive\2014\bin\win32`,
 * `%ProgramFiles%\MiKTeX 2.9\miktex\bin\x64`,
 * `%ProgramFiles(x86)%\MiKTeX 2.9\miktex\bin`,

depending on your operating system.

## useMasterFileSearch
**Default**: `true`

Enables naive search for master/root file when building distributed documents. Does not affect Magic Comments functionality.