# Rules
```
alert udp any any -> any any (ttl:123; prefilter; sid:1;)
drop tcp any any -> any any (msg:"Dir Command - Possible Remote Shell"; content:"dir"; sid:10000001;)
```

# suricata.yaml
```
threading:
 cpu-affinity:
   - management-cpu-set:
       cpu: [ "1-10" ]  # include only these CPUs in affinity settings
   - receive-cpu-set:
       cpu: [ "0-10" ]  # include only these CPUs in affinity settings
   - worker-cpu-set:
       cpu: [ "18-35", "54-71" ]
       mode: "exclusive"
       prio:
         low: [ 0 ]
         medium: [ "1" ]
         high: [ "18-35","54-71" ]
         default: "high"
```

# configure
```
./configure --enable-dpdk --enable-af-packet \
--prefix=[path]/DPDK_SURICATA-4_1_1/myconf/ \
--bindir=[path]/DPDK_SURICATA-4_1_1/myconf/bin \
--sbindir=[path]/DPDK_SURICATA-4_1_1/myconf/sbin \
--libexecdir=[path]/DPDK_SURICATA-4_1_1/myconf/libexec \
--sysconfdir=[path]/DPDK_SURICATA-4_1_1/myconf/sysconf
```
# stats
```
suri-stats -s -c capture.kernel_drops,capture.kernel_packets,decoder.ethernet,decoder.ipv4,decoder.pkts -S [path]/DPDK_SURICATA-4_1_1/suricata-5.0.3/myconf/var/log/suricata/stats.log -v
suri-stats -p -c decoder.pkts,decoder.ipv4,decoder.ipv6 -S -o /tmp/out.png stats.log
```