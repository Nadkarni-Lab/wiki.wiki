### MIMIC III Benchmarks

The MIMIC III Benchmarks project by Harutyunyan _et al_ provides a set of benchmark tasks which can be used to evaluate models on MIMIC III clinical data. The paper is at [https://arxiv.org/abs/1703.07771](https://arxiv.org/abs/1703.07771). The project code at [https://github.com/YerevaNN/mimic3-benchmarks](https://github.com/YerevaNN/mimic3-benchmarks) needs a virtual environment with Python 2.7. Anaconda environments should be deactivated with `conda deactivate` and the `PYTHONPATH` environment variable should be cleared with `unset PYTHONPATH`, so newer Python packages don't interfere with older ones in the virtual environment. `virtualenv` for Python 2.7 can be downloaded with `wget https://bootstrap.pypa.io/virtualenv/2.7/virtualenv.pyz`. So long as no Python 3 module is loaded (`module purge`), the requisite virtual environment can then be created and activated with `python virtualenv.pyz venv` followed by `source venv/bin/activate`.

The benchmark preparation code itself is quite heavy and should ideally be run on a compute node, possibly by `ssh`-ing into an interactive LSF session in `tmux` with `bsub -P acc_<acc_name> -q interactive -n 1 -W 2:00 -R rusage[mem=3000] -Is /bin/bash`. The two hours requested should suffice. However, we suspect it is single-threaded and may not necessarily cause a problem if run on a login node.

### Understand how shell startup scripts work
[Unix shell initialization](https://github.com/pyenv/pyenv/wiki/Unix-shell-initialization)

[Shell startup scripts](https://blog.flowblok.id.au/2013-02/shell-startup-scripts.html)