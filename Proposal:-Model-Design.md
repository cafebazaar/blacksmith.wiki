## Tree of the data stores inside etcd
The idea is to compile those configs by merging yaml chunks stored in etcd, in a tree like this:
```
aghajoon
  ├─ default                      (group name)
  │   ├─ cloud-config
  │   │   ├─ customizations
  │   │   └─ deis
  │   ├─ ignition-config
  │   │   └─ bootstrap-disk
  │   └─ variables
  ├─ postgres-farm                (another group)
  │    ⋱
  └─ nodes
      ├─ 382c4ab5f7a3
      └─ 382c4ab5f7f0
```

### Example content for key=`aghajoon/default/cloud-config/customizations`
```yaml
coreos:
  units:
    - name: increase-nf_conntrack-connections.service
      command: start
      content: |
        [Unit]
        Description=Increase the number of connections in nf_conntrack. default is 65536

        [Service]
        Type=oneshot
        ExecStartPre=/usr/sbin/modprobe nf_conntrack
        ExecStart=/bin/sh -c "sysctl -w net.netfilter.nf_conntrack_max=262144"
write_files:
  - path: /etc/environment
    owner: core
    content: |
      public_ipv4={{.IP}}
```

### Example content for key=`aghajoon/postgres-farm/variables`
```yaml
coreos-version: 766.4.0             # Required key
dhcp-range: 10.0.14.1,10.0.15.254   # Optional, no dhcp-range means no IP assignment
ssh_authorized_keys:
  - "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC0g+ZTxC7weoIJLUafOgrm+h..."
auto-config:                        # Necessary configs for these services will
  - etcd2                           # automatically be added to cloud-config
  - fleet
```

### Example content for key=`aghajoon/nodes/382c4ab5f7a3`
```yaml
group: postgres-farm                # Optional. default is 'default'!
meta-data: "role=worker,cabinet=two,disk=spinning"   # default=""
dhcp-ip: 10.0.15.254                # Optional, but will be set on dhcp assignment (as the lease object)
```

## List of built-in variables
* `IP`: e.x. `10.0.1.17`
* `MAC`: e.x. `382c4ab5f7a3`
* `ETCD_SERVERS`: e.x. `http://10.0.0.101:4001,http://10.0.0.102:4001,http://10.0.0.103:4001`
