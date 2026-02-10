This week, we discussed containerization, specifically using Docker.

To set up Docker on my Ubuntu system, the system must first be given a valid network config. This is done via netplan, and is achieved by editing /etc/netplan/00-installer-config.yaml to include the following:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 10.0.5.12/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
```
Then run `netplan apply` to apply the network config.

Additionally, you must add your sudo user to the sudo group rather than the wheel group.