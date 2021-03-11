Possible and planned features:
- Proper documentation via readthedocs
- Tests
- Option to suppress saving code
- ~~Handle number collection name correctly~~ (91c6526)
- Local jobs as workers: Get jobs from PENDING pool, don't just run predefined list.
- SEML partition on personal node for Slurm tests
- ~Warning if parameter defined twice on same level, priority for more specific parameters. Current bug: Parameter defined twice on different levels -> creates duplicate experiments~ (8240045)
- ~Detect duplicates within one config~ (a37d016)
- `jupyter` command for starting a Slurm job with a Jupyter notebook
- `--output-to-console` still outputs to file.
- `--no-file-output` argument.
- Make `--debug` work with Slurm via interactive jobs (srun).
- integrate with Tensorboard HParams for nicer evaluation
- detect any Slurm state instead of only whether the job got killed
- Recommend using separate DB for each user. Maybe provide installation instructions?
- Make Sacred optional (makes SEML easier for beginners, and Sacred might be discontinued at some point)
- No fixed/grid/random in subdictionary -> currently no error, just ignores values

Low priority:
- Integrate with PyTorch Lightning (what would this even mean? Some convenience functions?)
- Automatic hyperparameter optimization (via Sherpa, hyperopt, Optuna?) -> parallel, on Cluster
- Job chaining via sbatch `--dependency`
- suspend and restart experiments
