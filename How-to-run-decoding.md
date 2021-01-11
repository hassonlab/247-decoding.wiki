Make sure you set up [gsutil](https://cloud.google.com/storage/docs/gsutil_install#linux) first. You should be able to run `gsutil ls gs://247-podcast-data` without any errors.

## Set up

This should be done on a cluster, so `ssh` first.

```
git clone git@github.com:hassonlab/247-decoding.git
cd 247-decoding
make download-data
```

## Run

**Edit the `Makefile` to configure your run parameters (subject, pickles, lags, etc.).** The options are clearly documented in this file.

Use the following command to run all jobs on a SLURM cluster.

```
make run-decoding
```

Use `squeue` to monitor your jobs.

## Results

All results are saved in the `results` directory. You can use `aggregate_results.py` to create a CSV summary of all results, or `plot.py` to plot certain parts of the file. Look at the `Makefile`'s `plot` target for an example.
