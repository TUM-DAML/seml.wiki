Version 0.3:
- ~Option to suppress saving code~ (d91a5c4)
- ~Handle number collection name correctly~ (91c6526)
- ~Local jobs as workers: Get jobs from PENDING pool, don't just run predefined list.~ (#34)
- ~Warning if parameter defined twice on same level, priority for more specific parameters. Current bug: Parameter defined twice on different levels -> creates duplicate experiments~ (#31)
- ~Detect duplicates within one config~ (#31)
- ~`jupyter` command for starting a Slurm job with a Jupyter notebook~ (0617374)
- ~`--output-to-console` still outputs to file.~ (#34)
- ~`--no-file-output` argument.~ (#34)
- ~~Make `--debug` work with Slurm via interactive jobs (srun).~~ (#36)
- ~~Cancel stolen Slurm jobs~~
- Detect duplicates within the same block (#37)
- Custom errors without stack traces (#38)
- No fixed/grid/random in subdictionary -> currently no error, just ignores values (Daniel)
- `sbatch_options` templates in `settings.py` for easier management of commonly used combinations (e.g. cpu vs. gpu partition, phd vs. regular QoS) (Daniel)
- Clean up some old deprecations (Johannes, just before release)

Possible and planned features:
- SEML portable mode for publishing source code
- Proper documentation via readthedocs
- Tests
- integrate with Tensorboard HParams for nicer evaluation
- detect any Slurm state instead of only whether the job got killed
- Recommend using separate DB for each user. Maybe provide installation instructions?
- Make Sacred optional (makes SEML easier for beginners, and Sacred might be discontinued at some point)

Low priority:
- Integrate with PyTorch Lightning (what would this even mean? Some convenience functions?)
- Automatic hyperparameter optimization (via Sherpa, hyperopt, Optuna?) -> parallel, on Cluster
- Job chaining via sbatch `--dependency`
- suspend and restart experiments
