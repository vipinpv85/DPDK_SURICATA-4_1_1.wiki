``

# DPDK Suricata 3.0
***

1. proof of concept to run with 1 DPDK thread
2. tested on host and guest os with Intel NIC
3. DPDK version 2.0, 2.1 and 17.11
4. fixed EAL args
5. primitive zero-copy
6. No support for reassembly in DPDK thread
7. Primitive rule check
8. 1 RX threads for multiple niC

# DPDK Suricata 4.1.1
***


version 
1. DPDK 18.11.1
2. Suricata 4.1.1

Items did: 
1. Support for different vendor NIC
2. Use of flexible EAL args 

Items to do:
1. reassembly
2. pre ACL - rules offload
3. flatten buffer
4. external buffer
5. Flow caching
6. HW and SW accelerators

Items work in progress:
1. multiple RX for NIC -Queue pair
2. hybrid mode IDS|IPS together

```