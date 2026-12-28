## SLURM REST API test

For a test through docker, run as follows (from the `ubuntu26-slurm` folder):

```
$ docker build --no-cache . -t ubuntu26-slurm-rest
[...]

$ docker run -d -p 6820:6820 --hostname slurm ubuntu26-slurm-rest tail -f
f7e095ea1be8b7c91e4804200a327e1d4498899500c207c3152fa34011becb09

$ export TOKEN=$(docker exec ff scontrol token username=test01 lifespan=600 | sed 's/^SLURM_JWT=//')

$ export CA=./tls/ca.pem

$ ./tests/test_slurmrestd.sh 
ping
token made from the fixed key, without scontrol
accounting jobs (slurmdbd), with both tokens
# wrong token (slurm 23.11 returns 500) # FIXME
plain http is refused
python with strict TLS checks (default in python >= 3.13)
submit a job
job 8
list jobs
cancel the job
Command scontrol not available, skip check of 'JobState=CANCELLED'
all good
```


For a direct test from within the container, run the same but with
```
$ export TOKEN=$(scontrol token username=test01 lifespan=600 | sed 's/^SLURM_JWT=//')
$ export CA=/etc/slurm/tls/ca.pem
```


## `/slurm` and `/slurmdb` endpoints

The same `slurmrestd` (same HTTPS port `6820`) serves two paths:

- `/slurm/v0.0.41/...` asks `slurmctld` about current jobs, like `squeue`. A finished job disappears from it after a few minutes.
- `/slurmdb/v0.0.41/...` asks `slurmdbd`, the accounting database, about past jobs, like `sacct`. Finished jobs stay there (e.g. `GET /slurmdb/v0.0.41/jobs`).

Authentication is the same for both: same headers (`X-SLURM-USER-NAME`, `X-SLURM-USER-TOKEN`) and same JWT, so a token made from the fixed test key works for both paths.
