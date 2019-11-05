``

# DPDK Suricata 3.0
***

1. proof of concept to run with 1 DPDK thread
2. tested on host and guest os with Intel NIC
3. DPDK version 2.0, 2.1 and 17.11
4. Static entry for EAL args
5. primitive zero-copy (single mbuf)
6. No support for reassembly in DPDK thread
7. Primitive rule check (type or protocol only)
8. 1 RX threads for multiple NIC for 1G NIC and 1:1 for RX thread for 10G and more

# DPDK Suricata 4.1.1
***

version 
1. DPDK 18.11.1
2. Suricata 4.1.1

Items did: 
1. Support for different vendor NIC
2. Use of user desired flexible EAL args 
3. multiple RX for NIC -Queue pair

Items to do:
1. reassembly
2. pre ACL - rules offload
3. flatten buffer with external buffer
4. Flow caching
5. HW and SW accelerator code path

Items work in progress:
1. hybrid mode IDS|IPS together

```