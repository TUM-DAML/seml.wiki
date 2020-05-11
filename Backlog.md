Possible and planned features:
- Proper documentation via readthedocs
- Tests
- SEML partition on personal node for Slurm tests
- Warning if parameter defined twice on same level
- `jupyter` command for starting a Slurm job with a Jupyter notebook
- `--interactive` option: Supersedes `--output-to-console`. If not local: start interactive job and connect with its output (this enables debugging on the cluster)
- investigate why `queue` command became so slow
- integrate with Tensorboard HParams for nicer evaluation
- detect Slurm state instead of only killed

Low priority:
- Automatic hyperparameter optimization (via Sherpa, hyperopt, Optuna?) -> parallel, on Cluster
- Integrate with PyTorch Lightning
- Job chaining via sbatch `--dependency`
- suspend and restart experiments
