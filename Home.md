
# Submitting project packages to CRAN

1. Coverage should be 100%
2. Follow http://r-pkgs.had.co.nz/release.html on versioning and other issues
3. Any time we use data.frame, use stringsAsFactors = FALSE
4. Make sure any subset of a data.frame i.e. dat[, ] uses drop = FALSE
5. Remove cheeky tests and comments in code
6. Run goodpractice functions on package and must pass
7. Use seq_len etc instead of 1:nrow etc. 
8. Use styler to make code conform to tidyverse style
9. Spell check via https://github.com/ropensci/spelling
10. Depend on R version >= current r-oldrel at time of release
11. Even points are for CRAN, odd points are for drat
    - Import cran versions of other packages if possible, otherwise will have to wait on their release 
12. Error messages - <http://style.tidyverse.org/error-messages.html>
13. Has today's date when you submit in DESCRIPTION
14. Includes cran-comments.md, and that text is pasted into "Comments" window on CRAN web form
    - In general it is hard to add new fields to DESCRIPTION despite what is said in "Writing R Extensions" under Section 1.1.1 (https://cran.r-project.org/doc/manuals/R-exts.html#The-DESCRIPTION-file). In general we should avoid this.
    - If implementing a method that is relatively new/uncommon, cite it in the DESCRITION file using `Author (Year) <doi:XXX>`
15. Prefer `is.numeric` predicates over `!is.null` 
16. If there is compiled code, run check with `--use-valgrind` to check for memory issues
17. Every step should have Steps should all have an inherit tag - @inheritparams declare_internal_inherit_params
18. Run all skipped tests (some are too long for CRAN)


# After acceptance

1. Make a github release from master with version number tag
2. Increment version to the next odd point - travis and appveyor should generate new 

# Development releases

Development releases have an odd point (eg 0.3, 1.7 etc).  These are built continuously from the master branch by Travis and hosted via drat at https://r.declaredesign.org . 

Because of this automation, don't merge anything to master that is broken or would be considered too rough for a power user to figure out. You may bump the patch version if you so desire. 

# Updating documentation

To install our version of `pkgdown`:
``` r
devtools::install_github("aaronrudkin/pkgdown")
```


To run:
``` bash
R --vanilla -e "pkgdown::build_site()"
```