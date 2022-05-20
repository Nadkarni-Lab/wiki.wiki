Trying to do a multi-GPU grid search for hyperparameter optimization with XGBoost by passing the argument `n_jobs=4` to `GridSearchCV` will fail because it doesn't tell XGBoost which GPU to use. This can be overcome by (roughly) subclassing `sklearn.model_selection.GridSearchCV` and modifying the `with parallel:` block as follows:
```
N_GPU = 4
q = Queue(maxsize=N_GPU)
for i in range(N_GPU):
    q.put(i)

def runner(estimator, *args, **kwargs):
    gpu_id = q.get()
    estimator.set_params(gpu_id=gpu_id)
    ret_val = fit_and_score(estimator, *args, **kwargs)
    q.put(gpu_id)
    return ret_val
```
Finally, two more changes are needed:
1. add argument `backend='threading'` to the call to `Parallel()`, and
1. replace `delayed(_fit_and_score)` with `delayed(runner)`.