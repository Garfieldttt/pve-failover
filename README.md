# pve-failover

Replication and automatic failover for Proxmox VE VMs between two standalone hosts. No cluster, no QDevice, nothing from the hoster.

I have two Proxmox hosts at Hetzner in different datacenters, 33 ms apart. That's too much for a real cluster (corosync wants low latency), so no pvesr and no HA manager. pve-zsync can replicate without a cluster, but if a host dies you start the copies by hand. I wanted it to work like Proxmox HA does, so I built it into one Ansible playbook.

You put the tag `failover-replicate` on a VM and that's it.

## What it does

- Replicates every tagged VM to the other host with pve-zsync (ZFS), both directions
- Every host checks every minute if the other one is still there
- Other host gone for 3 min and internet still up: it starts the copies of its VMs
- Host lost the other one AND the internet for 1 min: it's cut off and stops its own tagged VMs (that's the fencing part, so nothing runs twice)
- Host is back: the VMs move home live on the next run (failback)
- VM shut down or stopped in Proxmox stays off. Crashed or shut down inside the guest gets started again. Same as HA with request state started.
- Tag removed: job and copy are deleted
- VM recreated or restored from backup: the copy no longer matches, it gets thrown away and replicated again
- Registers the tag in Proxmox so you can just pick it from the list

The failover check runs on the hosts themselves (cron), so it works even if your Ansible box is on the host that just died.

Addresses, ZFS storage and pool are found by the playbook. The only thing you set is which two hosts belong together.

## Compared to Proxmox

I read the docs and the pvesr source on the host and tried to behave the same:

| | Proxmox (cluster) | pve-failover |
|---|---|---|
| replication | pvesr, default every 15 min | pve-zsync, every 5 min (your schedule) |
| snapshots kept | 1 per job | 1 per job |
| fencing | watchdog, reboot after 60 s without quorum | stop tagged VMs after 1 min without peer and internet |
| quorum | 3 votes (third node or QDevice) | the internet is the third vote |
| recovery | "about 2 minutes" | 3 to 4 min |
| failback | default on | always on |
| no common snapshot | error, you delete the copy by hand | copy discarded, full sync |
| VM deleted | only with purge, removes the job | copy stays |

## Requirements

- Two Proxmox VE hosts with ZFS. VMs with disks on something else are skipped with a warning.
- Same bridge names on both hosts, and the VM networks must work on both sides. Otherwise the VM starts on the other host but nobody can reach it. In my case a Hetzner vSwitch plus OPNsense CARP.
- VM IDs unique over both hosts
- Root SSH and ping between the hosts, ping to 1.1.1.1 / 9.9.9.9 / 8.8.8.8
- Ansible on some box that can reach both hosts as root. I use Semaphore.

## Setup

With plain Ansible, every 5 minutes from cron on your Ansible box:

```
*/5 * * * * ansible-playbook -i inventory.ini pve-failover.yml -e failover_nodes=pve1:pve2
```

`failover_nodes` has to be an extra var (`-e`), it's used for `hosts:`.

With Semaphore:

1. Both hosts in the inventory
2. Variable group with `failover_nodes: "pve1:pve2"`
3. Template on `pve-failover.yml`, schedule `*/5 * * * *`
4. Survey: `failover_action` (enum sync, failover, failback) and `failover_only_vmids` (string)

Then tag your VMs.

## By hand

- `failover_action=failover failover_only_vmids=100`: move VM 100 to the other host now. Clean shutdown, last sync, start there. With both hosts up it moves back on the next run (failback), so this is more for testing.
- `failover_action=failback`: move everything that runs on the wrong host back now

## Things to know

- If the original host died, you lose what changed since the last sync (max. 5 min). Same as Proxmox HA with replication.
- After a failback the VM is replicated again in full, Proxmox only sends the changes.
- Proxmox resets a hung host with the hardware watchdog. This doesn't. A host that hangs for more than 3 min and then comes back can run a VM twice until the next run stops one.
- onboot is turned off for tagged VMs, the playbook starts them. Removing the tag turns it back on.
- Domain controllers work, but think about it: a copy that is up to 5 min old is a USN rollback risk if something changed in AD in that time.
- Only tested with my two hosts so far.

## Files on the hosts

- `/usr/local/sbin/pve-failover` + root crontab entry: the failover check
- `/var/lib/pve-failover/`: what the host knows about the other one
- `/etc/cron.d/pve-zsync`: the pve-zsync jobs (cron date set to 31 Feb, Ansible runs the syncs)

## License

GPL-3.0
