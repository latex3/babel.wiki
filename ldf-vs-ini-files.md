## Incompatibilities

`galician` and `spanish` are not compatible, because they define a macro with the same name.

## ldf files not working with some engine

`hebrew`. Doesn’t work with `luatex`. Recently, an error was added to inform it’s not compatible with this engine. Very likely, this idea, ie, raising error or warnings, can be extended to other problematic cases.

## Dependencies 

* (pdf) `hindi` requires `velthuis` and the program `devnag`.
* (pdf) `arabic` and `farsi` requires `arabi`.
* (pdf) `ethiop` [sic] requires `ethiop`

## Non-standard names

* `ethiop`

## Stubs

There are now ‘stubs’ for many languages. They has been generated automatically: https://latex3.github.io/babel/guides/index-locale.html . Since the pages are hosted in GitHub, pull requests are possible: https://github.com/latex3/babel/tree/docs.



