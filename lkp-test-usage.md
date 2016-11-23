# some lkp-test usage records

## env
ubuntu 16.04

## download 
`git clone git://git.kernel.org/pub/scm/linux/kernel/git/wfg/lkp-tests.git`

OR

`git clone https://github.com/fengguang/lkp-tests.git`

## pre-require 
` apt-get install ruby ruby-git linux-tools-common` 

linux-tools-common pkg contains perf tool.

## setup env
```
cd lkp-tests
export LKP_SRC=$PWD
export PATH=$PATH:$LKP_SRC/bin

lkp help
```

## Install packages for a job

```
	# browse and select a job you want to run, for example, jobs/hackbench.yaml
	ls $LKP_SRC/jobs
	lkp install $LKP_SRC/jobs/hackbench.yaml
```

## Run one atomic job

```
	lkp split-job $LKP_SRC/jobs/hackbench.yaml
	# output is:
	# jobs/hackbench.yaml => ./hackbench-1600%-process-pipe.yaml
	# jobs/hackbench.yaml => ./hackbench-1600%-process-socket.yaml
	# jobs/hackbench.yaml => ./hackbench-1600%-threads-pipe.yaml
	# jobs/hackbench.yaml => ./hackbench-1600%-threads-socket.yaml
	# jobs/hackbench.yaml => ./hackbench-50%-process-pipe.yaml
	# jobs/hackbench.yaml => ./hackbench-50%-process-socket.yaml
	# jobs/hackbench.yaml => ./hackbench-50%-threads-pipe.yaml
	# jobs/hackbench.yaml => ./hackbench-50%-threads-socket.yaml

	lkp run ./hackbench-50%-threads-socket.yaml
```

## Check result
```
	lkp result hackbench
```
