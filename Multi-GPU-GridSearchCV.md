Trying to do a multi-GPU grid search for hyperparameter optimization with XGBoost by passing the argument `n_jobs=4` to `GridSearchCV` will crash because GridSearchCV doesn't tell XGBoost which GPU to use. This can be overcome by (roughly) subclassing `sklearn.model_selection.GridSearchCV` and modifying the `with parallel:` block as follows:
```
N_GPU = 4
q = Queue(maxsize=N_GPU)
for i in range(N_GPU):
    q.put(i)

def runner(estimator, *args, **kwargs):
    gpu_id = q.get()
    estimator.set_params(gpu_id=gpu_id)
    ret_val = _fit_and_score(estimator, *args, **kwargs)
    q.put(gpu_id)
    return ret_val
```
Finally, three more changes are needed:
1. add argument `backend='threading'` to the call to `Parallel()`,
2. replace `delayed(_fit_and_score)` with `delayed(runner)`, and
3. add the necessary imports

Limitations:
* the number of GPUs is hardcoded.
* this will likely crash if all four GPUs aren't exclusively available.
* works with the `threading` backend for `joblib` but is not expected to work with the default `loky` backend because the state of the queue _may_ not be shared between processes as it is between threads.