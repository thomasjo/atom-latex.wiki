Many of the build settings in the settings page of the `latex` package can be
overridden on a per file basis. One way to override specific build settings is
to use "magic" TeX comments in the form of `% !TEX <name> = <value>`. Another
way to override build settings is to use a [YAML] formatted file with the same
name as your root LaTeX file, but with an extension of `.yaml`. The settings and
values that can overridden via either method are listed in the table below. More
details can found at [Overridding Build Settings].

| Name                          | Value                                          | Use                                                                                  | Alternate Names                               |
|:------------------------------|:-----------------------------------------------|:-------------------------------------------------------------------------------------|:----------------------------------------------|
| `cleanPatterns`               | comma separated patterns, e.g. `**/*.blg, foo` | Specify patterns to use for `latex:clean`                                            | None                                          |
| `enableSynctex`               | `yes`, `no`, `true` or `false`                 | Override SyncTeX setting                                                             | None                                          |
| `enableShellEscape`           | `yes`, `no`, `true` or `false`                 | Override shell escape setting                                                        | None                                          |
| `enableExtendedBuildMode`     | `yes`, `no`, `true` or `false`                 | Override extended build mode setting                                                 | None                                          |
| `engine`                      | `pdflatex`, `lualatex`, etc.                   | Override the LaTeX engine to use for build.                                          | `program`                                     |
| `moveResultToSourceDirectory` | `yes`, `no`, `true` or `false`                 | Override move result to source directory setting                                     | None                                          |
| `outputFormat`                | `dvi`, `ps` or `pdf`                           | Override the output format                                                           | `format`                                      |
| `jobNames`                    | comma separated names, e.g. `foo, bar`         | Control the number and names of build jobs.                                          | `jobnames` or `jobname` for a single job name |
| `outputDirectory`             | directory path, e.g. `build`                   | Specify the output directory that should be used.                                    | `output_directory`                            |
| `producer`                    | `dvipdf`, `dvipdfmx`, `xdvipdfmx` or `ps2pdf`  | Override the PDF producer                                                            | None                                          |
| `root`                        | file path, e.g. `../file.tex`                  | Specify the root file that should be built. Only available via "magic" TeX comments. | None                                          |
