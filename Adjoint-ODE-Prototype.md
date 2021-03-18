The adjoint ODE prototype is scheduled for an experimental evaluation phase until Easter (beginning of April 2021). The current design doc for this feature [can be found here](https://github.com/stan-dev/design-docs/pull/37). The PR of the prototype [is here](https://github.com/stan-dev/math/pull/1905). The current plan as of 9th of March is to finish coding off this feature during April based on the feedback gathered from users. Should everything work out as planned, then we can use this function starting with the mid May Stan version.

The implementation in Stan Math is based on the CVODES library. Hence, a good ressource on the method and the exposed control parameters is the [CVODES user guide](https://computing.llnl.gov/sites/default/files/public/cvs_guide-5.7.0.pdf).

# Installing & running the prototype

We have an experimental version of cmdstan prepared which can be used easily with `cmdstanr` [from here](https://github.com/rok-cesnovar/cmdstan/releases/download/adjoint_ODE_v2/cmdstan-ode-adjoint-v2.tar.gz):

```R
library(cmdstanr)

if(FALSE) {
    ## run if needed
    install_cmdstan(release_url = "https://github.com/rok-cesnovar/cmdstan/releases/download/adjoint_ODE_v2/cmdstan-ode-adjoint-v2.tar.gz", cores = 4)
}
example_model <- file.path(cmdstan_path(), "examples", "linked-mass-flow", "linked-mass-flow.stan")

base_data <- list(rel_tol=1e-6,
                  abs_tol=1e-6,
                  max_num_steps=10000,
                  adjoint_integrator=1,
                  system_size=5,
                  num_obs=8,
                  sigma_sim=2.0,
                  sigma_y=0.2,
                  num_checkpoints = 250, ## number of steps between checkpoints
                  solver_f = 2, ## forward solver:  1 = Adams, 2 = BDF
                  solver_b = 2  ## backward solver: 1 = Adams, 2 = BDF
                  )

base_data_bdf <- modifyList(base_data, list(adjoint_integrator=0))

mod <- cmdstan_model(example_model)

fit_adj <- mod$sample(base_data, chains=1, seed=45345, init=0, iter_sampling=50, iter_warmup=50)
fit_bdf <- mod$sample(base_data_bdf, chains=1, seed=45345, init=0, iter_sampling=50, iter_warmup=50)


fit_adj$time()
fit_bdf$time()
```

# Goals of experimental feature evaluation

We would like to better understand the adjoint ODE method in order to integrate the method as good as possible into Stan. The key goals of the experimental phase are

- get feedback on how the new method performs on (large) user problems
- gain experience on the control parameters
- find out which control parameters are useful
- find out if some control parameters are **not** useful
- did we miss any control parameter which would be important
- get feedback on the utility of the simplified interface `ode_adjoint_tol`
   * Should we keep this function?
   * Did the defaults set for the control parameters work well for the problem at hand?

It would be good if users roughly describe their ODE problem shortly. This description should include

- number of ODE states N
- number of parameters M which actually vary
- number of parameters held fixed
- do the initials vary
- what is known about the stiffness of the system?
- further relevant bits

# Control parameters

The proposed function has the following signature:

```stan
vector[] ode_adjoint_tol_ctl(F f,
    vector y0,
    real t0, real[] times,
    real rel_tol_f, vector abs_tol_f,
    real rel_tol_b, vector abs_tol_b,
    real rel_tol_q, real abs_tol_q,
    int max_num_steps,
    int num_checkpoints,
    int interpolation_polynomial,
    int solver_f, int solver_b
    T1 arg1, T2 arg2, ...)
```

The arguments are:  
1. ```f``` - User-defined right hand side of the ODE (`dy/dt = f`)  
2. ```y0``` - Initial state of the ode solve (`y0 = y(t0)`)  
3. ```t0``` - Initial time of the ode solve  
4. ```times``` - Sorted arary of times to which the ode will be solved (each
  element must be greater than t0)  
5. ```rel_tol_f``` - Relative tolerance for forward solve (data)  
6. ```abs_tol_f``` - Absolute tolerance vector for each state for
   forward solve (data)  
7. ```rel_tol_b``` - Relative tolerance for backward solve (data)  
8. ```abs_tol_b``` - Absolute tolerance vector for each state backward solve (data)  
9. ```rel_tol_q``` - Relative tolerance for backward quadrature (data)  
10. ```abs_tol_q``` - Absolute tolerance for backward quadrature (data)  
11. ```max_num_steps``` - Maximum number of timesteps to take in integrating
  the ODE solution between output time points for forward and backward
  solve (data)  
12. ```num_checkpoints``` number of steps between checkpointing forward
    solution (data)  
13. ```interpolation_polynomial``` can be 1 for hermite or 2 for
    polynomial interpolation method of CVODES  
14. ```solver_f``` solver used for forward ODE problem: 1=Adams,
    2=bdf
15. ```solver_b``` solver used for backward ODE problem: 1=Adams,
    2=bdf
16. ```arg1, arg2, ...``` - Arguments passed unmodified to the ODE right


The signature of the simplified function is:

```stan
vector[] ode_adjoint_tol(F f,
    vector y0,
    real t0, real[] times,
    real rel_tol, real abs_tol,
    int max_num_steps,
    T1 arg1, T2 arg2, ...)
```

The arguments are:  
1. ```f``` - User-defined right hand side of the ODE (`dy/dt = f`)  
2. ```y0``` - Initial state of the ode solve (`y0 = y(t0)`)  
3. ```t0``` - Initial time of the ode solve  
4. ```times``` - Sorted arary of times to which the ode will be solved (each
  element must be greater than t0)  
5. ```rel_tol``` - Relative tolerance for all solves (data)  
6. ```abs_tol``` - Absolute tolerance for all solves (data)  
7. ```max_num_steps``` - Maximum number of timesteps to take in integrating
  the ODE solution between output time points for forward and backward
  solve (data)  
8. ```arg1, arg2, ...``` - Arguments passed unmodified to the ODE right
hand side. The types ```T1, T2, ...``` can be any type, but they must match
the types of the matching arguments of ```f```.

The buest guesses based on preliminary experiments for the remaining
tuning parameters are then set as

- same relative tolerance in all problems
- `abs_tol_f = abs_tol / 100`
- `abs_tol_b = abs_tol / 10`
- `abs_tol_q = abs_tol`
- $250$ steps between checkpoints
- bdf solver for forward and backward solve
- polynomial method for forward function approximation
