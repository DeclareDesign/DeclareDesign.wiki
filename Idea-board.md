# Docs
- More detail in help files / spelling check throughout help files

# Integrations

- Qualtrics, SurveyCTO, ODK app to export active survey as a fabricatr call

# Names and Labels
Default names and labels for all objects to allow these two behaviors:
  design <- population / assignment
  design$population 
  replace(design, population, population2)

# Summary and accessing design
- summary(design, verbose = FALSE) to produce a tabular result with number, name, label, type, and formula of steps
- get_step(design, type = estimand) to get list of steps
- find_object(design, name) find address of an object in a design; eg  my_hidden_function
- get_object(design, name, address)
- get an object in a design; eg  my_hidden_function

# Study Implementation
- get_sample(design, data)
- get_assignment(design, data)
- get_estimates(design, data)
- Write a vignette that describes downloading a design and using background data to do all these things

# Easier modifications of design diagnosis
- diagnose_design(design, diagnosands = c(bias, coverage, one_i_made_up))
- diagnose_design(design, diagnosands = c(default_diagnosands, one_I_made_up))
 
# Bootstrap behavior
- Give warning if top level sims < 10
- Multilevel diagnosands: proper handiling of SATE v PATE

# Representing diagnoses
- print number of sims at top of diagnosis table
- print bootstrap sims at top of diagnosis table
- print.xtable(diagnosis) reshapes resutls to place (se) under items, like reshape_diagnoses
- plot.diagnosis(variation, diagnosand, ...) plots diagnosand after expand_design with bands to show 95% confidence

# Estimation:
- Add an easy way to transform a coefficient or do a test of combinations of coefficients

# Compare Designs
- eg using `diff` applied to two concise design summary objects and two diagnoses

# Randomizr
- block_ra(blocks = c(A,B))  --> block_ra(blocks = paste(A,B)) 
  handles n-length vector of probabilities; and sums up to block if relevant
- N = m = 1 done deterministically in block_ra (note: in progress, see PRs)
- load balancing

# Write ups
pregister_design(...) seeks attributes​