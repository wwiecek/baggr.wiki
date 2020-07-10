# Adding new models to baggr

__This is work in progress lsit for v0.6 release of baggr.__

## Checklist 

See the rest of this document for instructions on how to implement these elements

* Add .stan model
* Update `names.R` with model label and data type specifications
* Update `auto_prior.R` with prior specifications
* Update  `convert_inputs.R` with data specifications/conversions
* Specify trt effect names as necessary in `baggr.R` (`effects`) - optional if there is one-dimensional treatment effect
* Check that `remove_data_for_prior_pred()` has all the names of data inputs (necessary for running prior predictive models)

Post-processing:
* Add calculations of `treatment_effect` and `group_effects` that are model-specific
* Add a pooling metric calculation that's specific to the model


## Adding .stan models

__Work in progress.__


## R: first steps 

* All models are ran through `baggr()`. 
* Basic labels and data-model relationships are given by `names.R`
* Each data input will have to pass through `detect_input_type()`. This simple function tries to tell apart individual (binary or continuous) and pooled data and whether baseline/control values are available. 

## Preparing data and priors to run the model

* To be able to run any model, data and priors need to be parsed by two internal functions, `prepare_prior()` and `convert_inputs()`. Their outputs are combined into a single list that is then used by .stan model.
* `convert_inputs()` contains rules for which types of data are allowed for which models (see `model_data_types` and `data_type_names` in `names.R`). It also accounts for scenarios where `model` is not defined. If the supplied data-model combination is allowed, it will return a list (within a `structure()` with some attributes) that has data inputs that are appropriate for the .stan model (minus `data{}` regarding prior)
* `prepare_prior()` returns a named list of priors which is suitable for the .stan model. Similarly to `convert_inputs()`, most of code is model-specific, with some checks before and after. 
    + Priors are gradually added into a `prior_list()` 
    + For each model we must check if the appropriate priors are defined or given as `NULL`
    + If prior is not defined in the latter case, the "automatic" prior definition is given, probably depending on scale of data
    + If the prior is defined, `set_prior_val` is used to add it to the list of priors.
    + Once all priors have been added, we `check_eligible_priors()` and give errors if they do not conform to a predefined list.

## Running the model

* For some new models it may be necessary to define `effect` within `baggr()` call. The dimensionality of this effect should follow number of mean TEs estimated by the model. THis can be dynamic, see e.g. models of quantiles where any number (greater than 2) of quantiles can be regressed.
* You must also define `effect` vector (see `baggr.R`) for models which have more than 1 treatment effect parameters (Note: control-specific parameters are not counted)
* Each model has to have a posterior predictive version

## Working with the results

* `treatment_effect` and `group_effects` are the two main functions for working with results. Adding model-specific rules here is limited to defining names of parameters to extract
* Default plotting does not need any additions as it depends on treatment and group effect functions
* Likewise for `effect_draw()`.
 

