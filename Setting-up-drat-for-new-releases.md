Once a build is created, run `drat::insertPackage("/path/to/build", "docs/")`.

## Local building:

- `devtools::build()` (or `make build`) to create source build
- `devtools::build(binary = TRUE)` to create binary

## Windows building:

- `make check-win` to run windows builder on current R version; email will include link to .zip.
- `make check-win-old` to run windows builder on previous R version; email will include link to .zip.

## Mac bulding:

- `make check_mac` to run mac builder on current R version; email will include link to .tgz.

Currently `drat::insertPackages` doesn't work properly for M1 mac packages. Work-around is to place the .tgz file in bin/macosx/big-sur-arm64/contrib/4.X, then run the following:

```r
tools::write_PACKAGES("bin/macosx/big-sur-arm64/contrib/4.X/", type = "mac.binary", latestOnly = FALSE)
```