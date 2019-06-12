Welcome to the DPDK_SURICATA-4_1_1 wiki!

# Purpose
To figure out the limitations in getting higher Mpps (Million Packet per Second) on Suricata IDS|IPS in worker mode and suggest an alternative with DPDK (Data Plane Development Kit).

# Goals
* Increase Mpps to worker cores.
* Filter required packet for worker threads in Suricata.
* Allow SW offload of DPDK to be handed over to HW offload to HW.

## Purpose
integrate DPDK PMD to Suricata read method under worker mode

## Planned Work

 - Run on dockers
 - ACL filtering for simplified rules
 - Packet decrypt in userspace
 - Hyperscan for rules context matching before worker thread processing.
