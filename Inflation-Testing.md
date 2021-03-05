# Overview:

You need a case where we expect the inflation to do something. Since all the models use the same inflation code, it doesn't matter which model. The test should be fast. Since some of these algorithms adapt, the test should have multiple assimilation cycles. All locations are treated similarly, so any location will do. If the localization is large enough to impact more than one location - this is a sufficient test to ensure that spatially-varying inflations vary spatially and spatially-constant inflations are spatially constant.

## Fortran

I chose to use the Lorenz 96 model for the test. I created a single identity observation (-10) and repeated it for 3 cycles - since `time_step_seconds` is 3600 seconds  (i.e. times 0,0 ... 3600,0 ... 7200,0) ran it through _perfect_model_obs_, and then manually biased the observation to force the separation of the observation value and the ensemble. I also changed the model forcing (_pmo_ was run with 8.0, _filter_ with 9.0) for the same reason. I left the cutoff at 0.02 which results in impacting 3 spatial locations (#9,#10,#11). I used the model states that result from running _workshop_setup.csh_ or _quickbuild.csh_.

To recap the input.nml I was using for the inflation testing:
```
   inf_initial        =       1.1,       1.2
   inf_sd_initial     =       0.6,       0.6
   inf_initial        =       1.1,       1.2
   inf_lower_bound    =       0.1,       0.1
   inf_upper_bound    = 1000000.0, 1000000.0
   inf_damping        =       0.9,       0.9
   inf_sd_initial     =       0.6,       0.6
   inf_sd_lower_bound =       0.5,       0.5
   inf_sd_max_change  =      1.05,       1.05
   ...
   cutoff  = 0.02
   ...
   forcing = 9.00
```
Put another way:
```
diff inf_3_4/input.nml ../work/input.nml
55c55
<    obs_sequence_in_name = 'obs_seq.out.inf_test'
---
>    obs_sequence_in_name         = "obs_seq.out",
65c65
<    inf_flavor = 3, 4
---
>    inf_flavor                  = 2,                       0,
69,75c69,75
<    inf_initial = 1.1, 1.2
<    inf_lower_bound = 0.0, 0.0
<    inf_upper_bound = 1000000.0, 1000000.0
<    inf_damping = 0.9, 0.9
<    inf_sd_initial = 0.6, 0.6
<    inf_sd_lower_bound = 0.5, 0.5
<    inf_sd_max_change = 1.05, 1.05
---
>    inf_initial                 = 1.0,                     1.0,
>    inf_lower_bound             = 1.0,                     1.0,
>    inf_upper_bound             = 1000000.0,               1000000.0,
>    inf_damping                 = 0.9,                     1.0,
>    inf_sd_initial              = 0.6,                     0.0,
>    inf_sd_lower_bound          = 0.6,                     0.0,
>    inf_sd_max_change           = 1.05,                    1.05,
97c97
<    cutoff = 0.02
---
>    cutoff                          = 0.02,
133c133
<    forcing = 9.0
---
>    forcing           = 8.00,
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

