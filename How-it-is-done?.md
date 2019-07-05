# architecture

Ingress Side:
=============

```
DPDK NICS [0-n] ==> DPDK RX THREAD-1 ==> Reassembly ==> PRE-ACL ==> ENQ RING-1 
                ==> DPDK RX THREAD-2 ==>                        ==> ENQ RING-2
```

Egress Side:
============

```
DEQ RING-1 ==> SURICATA WORKER-1 ==> POST-ACL ==> Fragmention ==> DPDK TX Thread-1 ==> DPDK NICS [0-n] 
DEQ RING-2 ==> SURICATA WORKER-2                              ==> DPDK TX Thread-2 
DEQ RING-3 ==> SURICATA WORKER-3
DEQ RING-4 ==> SURICATA WORKER-4
```