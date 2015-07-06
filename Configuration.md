# Configuration

## alwaysOpenResultInAtom
**Default**: `false`

## builder
**Default**: `latexmk` — **Supported**: `latexmk`, `texify`

## cleanExtensions
**Default**: `.aux, .bbl, .blg, .fdb_latexmk, .fls, .log, .out, .pdf, .synctex.gz`

## customEngine
**Default**: (blank)

## enableShellEscape
**Default**: `false`

## engine
**Default**: `pdflatex` — **Supported**: `pdflatex`, `lualatex`, `xelatex`.

## moveResultToSourceDirectory
**Default**: `true`

Ensures that the output file produced by a successful build is stored together with the TeX document that produced it.

## openResultAfterBuild
**Default**: `true`

## openResultInBackground
**Default**: `true`

## outputDirectory
**Default**: (blank)

All files generated during a build will be redirected here. Leave blank if you want the build output to be stored in the same directory as the TeX document.

## skimPath
**Default**: `/Applications/Skim.app`

Full application path to Skim (OS X).

## sumatraPath
**Default**: `C:\\Program Files (x86)\\SumatraPDF\\SumatraPDF.exe`

Full application path to SumatraPDF (Windows).

## viewerPath
**Default**: (blank)

Full application path to your PDF viewer. Overrides Skim and SumatraPDF options.

## texPath
**Default**: (blank)

The full path to your TeX distribution's bin directory. Supports $PATH substitution.

## useMasterFileSearch
**Default**: `true`

Enables naive search for master/root file when building distributed documents. Does not affect Magic Comments functionality.
