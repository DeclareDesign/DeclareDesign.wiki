
# Submitting project packages to CRAN

1. Coverage should be 100%
2. Follow http://r-pkgs.had.co.nz/release.html on versioning and other issues
3. Any time we use data.frame, use stringsAsFactors = FALSE
4. Make sure any subset of a data.frame i.e. dat[, ] uses drop = FALSE
5. Remove cheeky tests and comments in code