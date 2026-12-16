# FireQOS

Prioritize HTTP/HTTPS over rsync

## Set up

```bash
apt install --no-install-recommends fireqos
```

Put this in `/etc/firehol/fireqos.conf`:

```text
interface46 enp0s31f6 uplink output rate 950mbit fq_codel
  class default commit 90% prio 0
  class rsync commit 10% prio 1
    match tcp sports 873,874
```

The server shapes its 1 Gbit/s uplink on `enp0s31f6` at `950mbit`. Rsync replies
on ports 873 and 874 go into `rsync`; HTTPS and everything else go into
`default`. Either class can borrow the other's unused bandwidth.

```bash
systemctl enable fireqos.service
systemctl restart fireqos.service
fireqos status uplink
```

## Roll back

```bash
systemctl disable --now fireqos.service
tc qdisc replace dev enp0s31f6 root fq_codel
tc qdisc show dev enp0s31f6  # should show "fq_codel" again
```
