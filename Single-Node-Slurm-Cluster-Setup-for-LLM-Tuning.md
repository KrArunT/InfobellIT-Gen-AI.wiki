# Single-Node Slurm Setup

## Prerequisites

- Ensure the single node has all required dependencies installed.
- Replace `localhost` with your single node's hostname, if necessary.

---

## Setting Up Users for Slurm and Munge
```bash
export MUNGEUSER=1001
sudo groupadd -g $MUNGEUSER munge
sudo useradd -m -c "MUNGE Uid 'N' Gid Emporium" -d /var/lib/munge -u $MUNGEUSER -g munge -s /sbin/nologin munge

export SLURMUSER=1002
sudo groupadd -g $SLURMUSER slurm
sudo useradd -m -c "SLURM workload manager" -d /var/lib/slurm -u $SLURMUSER -g slurm -s /bin/bash slurm
```

---

## Install Munge
```bash
sudo apt-get install -y munge
sudo chown -R munge: /etc/munge/ /var/log/munge/ /var/lib/munge/ /run/munge/
sudo chmod 0700 /etc/munge/ /var/log/munge/ /var/lib/munge/ /run/munge/
sudo systemctl enable munge
sudo systemctl start munge
```

---

## Install Slurm
```bash
sudo apt-get install -y slurm-wlm mariadb-server
```

---

## Configure MariaDB for Accounting (Optional)
For accounting purposes, configure MariaDB:
```bash
sudo mysql
grant all on slurm_acct_db.* TO 'slurm'@'localhost' identified by 'password' with grant option;
create database slurm_acct_db;
exit
```

---

## Configure Slurm

### Create Slurm Configuration Files
```bash
sudo mkdir /etc/slurm
sudo nano /etc/slurm/slurm.conf
```

Add the following content to `/etc/slurm/slurm.conf`:
```plaintext
ClusterName=single-node
SlurmctldHost=localhost
ProctrackType=proctrack/cgroup
ReturnToService=1
SlurmctldPidFile=/run/slurmctld.pid
SlurmdPidFile=/run/slurmd.pid
SlurmdSpoolDir=/var/spool/slurmd
SlurmUser=slurm
StateSaveLocation=/var/spool/slurmctld
TaskPlugin=task/affinity,task/cgroup
SchedulerType=sched/backfill
SelectType=select/cons_tres
SlurmctldLogFile=/var/log/slurm/slurmctld.log
SlurmdLogFile=/var/log/slurm/slurmd.log

NodeName=localhost CPUs=4 State=UNKNOWN
PartitionName=debug Nodes=ALL Default=YES MaxTime=INFINITE State=UP
```

### Set Up Logging and Directories
```bash
sudo mkdir /var/spool/slurmctld
sudo chown slurm:slurm /var/spool/slurmctld
sudo chmod 755 /var/spool/slurmctld

sudo mkdir /var/spool/slurmd
sudo chown slurm:slurm /var/spool/slurmd
sudo chmod 755 /var/spool/slurmd

sudo mkdir /var/log/slurm
sudo touch /var/log/slurm/slurmctld.log /var/log/slurm/slurmd.log
sudo chown -R slurm:slurm /var/log/slurm
sudo chmod 755 /var/log/slurm
```

---

## Start Slurm Services
```bash
sudo systemctl daemon-reload
sudo systemctl enable slurmctld
sudo systemctl start slurmctld
sudo systemctl enable slurmd
sudo systemctl start slurmd
```

---

## Verify Installation
Check the status of the services:
```bash
systemctl status slurmctld
systemctl status slurmd
```

If any service fails, try rebooting the system and rechecking the status.

---

## Running Slurm Jobs
### Submit a Test Job
Create a simple job script, e.g., `test_job.sh`:
```bash
#!/bin/bash
#SBATCH --job-name=test
#SBATCH --output=test.out
#SBATCH --ntasks=1
#SBATCH --time=00:01:00
#SBATCH --partition=debug

echo "Hello, Slurm!"
```

Submit the job:
```bash
sbatch test_job.sh
```

Check the job status:
```bash
squeue
```

---
```