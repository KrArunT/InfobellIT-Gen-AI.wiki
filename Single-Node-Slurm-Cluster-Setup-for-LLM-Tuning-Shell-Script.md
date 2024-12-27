Here's the single-node Slurm setup as a shell script:

```bash
#!/bin/bash

# Single-Node Slurm Setup Script

set -e  # Exit immediately if a command exits with a non-zero status.

# Define user IDs
MUNGEUSER=1001
SLURMUSER=1002

echo "Creating users for Munge and Slurm..."
sudo groupadd -g $MUNGEUSER munge || true
sudo useradd -m -c "MUNGE Uid 'N' Gid Emporium" -d /var/lib/munge -u $MUNGEUSER -g munge -s /sbin/nologin munge || true

sudo groupadd -g $SLURMUSER slurm || true
sudo useradd -m -c "SLURM workload manager" -d /var/lib/slurm -u $SLURMUSER -g slurm -s /bin/bash slurm || true

echo "Installing Munge..."
sudo apt-get update
sudo apt-get install -y munge
sudo chown -R munge: /etc/munge/ /var/log/munge/ /var/lib/munge/ /run/munge/
sudo chmod 0700 /etc/munge/ /var/log/munge/ /var/lib/munge/ /run/munge/
sudo systemctl enable munge
sudo systemctl start munge

echo "Installing Slurm and MariaDB..."
sudo apt-get install -y slurm-wlm mariadb-server

echo "Configuring MariaDB for Slurm Accounting..."
sudo mysql <<EOF
GRANT ALL ON slurm_acct_db.* TO 'slurm'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
CREATE DATABASE slurm_acct_db;
EOF

echo "Creating Slurm configuration files..."
sudo mkdir -p /etc/slurm
cat <<EOF | sudo tee /etc/slurm/slurm.conf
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
EOF

echo "Setting up directories and permissions..."
sudo mkdir -p /var/spool/slurmctld /var/spool/slurmd /var/log/slurm
sudo chown slurm:slurm /var/spool/slurmctld /var/spool/slurmd /var/log/slurm
sudo chmod 755 /var/spool/slurmctld /var/spool/slurmd /var/log/slurm
sudo touch /var/log/slurm/slurmctld.log /var/log/slurm/slurmd.log
sudo chown slurm:slurm /var/log/slurm/slurmctld.log /var/log/slurm/slurmd.log

echo "Starting Slurm services..."
sudo systemctl daemon-reload
sudo systemctl enable slurmctld
sudo systemctl start slurmctld
sudo systemctl enable slurmd
sudo systemctl start slurmd

echo "Verifying Slurm installation..."
systemctl status slurmctld
systemctl status slurmd

echo "Single-node Slurm setup complete!"
```

### How to Use
1. Save the script as `setup_slurm_single_node.sh`.
2. Make the script executable:
   ```bash
   chmod +x setup_slurm_single_node.sh
   ```
3. Run the script:
   ```bash
   ./setup_slurm_single_node.sh
   ```

This script automates the single-node Slurm setup process. Replace placeholders (like `password`) with actual values as needed.