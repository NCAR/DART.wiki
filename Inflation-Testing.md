# Overview:

You need a case where we expect the inflation to do something. Since all the models use the same inflation code, it doesn't matter which model. The test should be fast. Since some of these algorithms adapt, the test should have multiple assimilation cycles. All locations are treated similarly, so any location will do. Perhaps we should test two locations to ensure that the spatially-constant inflations are spatially constant and the spatially-varying inflations vary spatially.

## Fortran

I chose to use the Lorenz 96 model for the test. I created a single identity observation (-10) and repeated it for 3 cycles - I happen to use a 600 second assimilation window (i.e. times 0,0 ... 600,0 ... 1200,0) ran it through _perfect_model_obs_, and then manually biased the observation to force the separation of the observation value and the ensemble. I also changed the model forcing (_pmo_ was run with 8.0, _filter_ with 9.0) for the same reason. It probably doesn't make a difference with an single identity observation, but I left the cutoff at 1000000.0 (mostly because I started with the _input.workshop.nml_ - which has this (bogus) value). I used the model states that result from running _workshop_setup.csh_ or _quickbuild.csh_.

To recap the differences between the standard input.nml and the input.nml I was using for the inflation testing:
```
0[1228]flex_filter_input ~/<3>lorenz_96/work  % diff input.nml input.nml.inf_test 
65c65
<    inf_flavor                  = 2,                       0,
---
>    inf_flavor                  = 2,                       2,
69c69
<    inf_initial                 = 1.0,                     1.0,
---
>    inf_initial                 = 1.1,                     1.2,
72,74c72,74
<    inf_damping                 = 0.9,                     1.0,
<    inf_sd_initial              = 0.6,                     0.0,
<    inf_sd_lower_bound          = 0.6,                     0.0,
---
>    inf_damping                 = 0.9,                     0.9,
>    inf_sd_initial              = 0.6,                     0.6,
>    inf_sd_lower_bound          = 0.5,                     0.5,
94a95,97
> # the localization cutoff in this file is distributed is too
> # large for the model to converge.  to test that the model is 
> # doing a successful assimilation, change cutoff to 0.02 and rerun.
97c100
<    cutoff                          = 0.02,
---
>    cutoff                          = 1000000.0,
133c136
<    forcing           = 8.00,
---
>    forcing           = 9.00,
```

There is a duality between the inflation flavor specified as an integer and that specified by a string.

 |  character string            | integer |
 |  ----                        | --- |
 | 'NO_INFLATION'               |  0  |
 | 'OBS_INFLATION'              |  1  |
 | 'VARYING_SS_INFLATION'       |  2  |
 | 'SINGLE_SS_INFLATION'        |  3  |
 | 'RELAXATION_TO_PRIOR_SPREAD' |  4  |
 | 'ENHANCED_SS_INFLATION'      |  5  |


## Matlab

