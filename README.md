# pve-failover

Blog post (German): https://selfhosted.rzen.at/proxmox-failover-ohne-cluster/

Replication and automatic failover for Proxmox VE VMs between two standalone hosts. No cluster, no QDevice, nothing from the hoster. Just one Ansible playbook.

I have two Proxmox hosts at Hetzner in different datacenters, 33 ms apart. That's too much for a real cluster (corosync wants low latency), so no pvesr and no HA manager. pve-zsync can replicate without a cluster, but if a host dies you start the copies by hand. I wanted it to work like Proxmox HA does, so I built it.

You put the tag `failover-replicate` on a VM and that's it.

## What it does

- Replicates every tagged VM to the other host with pve-zsync (ZFS), both directions
- Every host checks every minute if the other one is still there
- Other host gone for 3 min and internet still up: it starts the copies of its VMs
- Host lost the other one AND the internet for 1 min: it's cut off and stops its own tagged VMs (that's the fencing part, so nothing runs twice)
- Host is back: the VMs move home live on the next run (failback)
- VM shut down or stopped in Proxmox stays off. Crashed, shut down inside the guest or host rebooted: it gets started again. Same as HA with request state started.
- Tag removed: job and copy are deleted
- VM recreated or restored from backup: the copy no longer matches, it gets thrown away and replicated again
- Registers the tag in Proxmox so you can just pick it from the list

The failover check runs on the hosts themselves (cron), so it works even if your Ansible box is on the host that just died.

Addresses, ZFS storage and pool are found by the playbook. The only thing you set is which two hosts belong together.

## What if Ansible is down?

The failover doesn't need Ansible. The check runs from cron on both hosts and each one decides itself. If the box with Ansible sits on the host that died, the other host still starts the copies.

What's missing without Ansible:

- No replication. The copies get older every minute, so an outage in that time loses more than 5 min.
- Newly tagged VMs are not set up, removed tags are not cleaned up
- Crashed VMs are not started again
- Failback waits until Ansible runs again, the VMs keep running on the other host

So better run Ansible on a box that is not on one of the two hosts, and check in your monitoring that the run goes through every 5 min. `pve-zsync list` shows the last sync per VM.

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

- Two Proxmox VE hosts with ZFS, not in a cluster
- Only VMs. LXC containers are not supported.
- VM disks on ZFS. VMs with disks on something else (e.g. `local` qcow2) are skipped with a warning. Move the disk to ZFS first (Disk Action > Move Storage).
- Same bridge names on both hosts, and the VM networks must work on both sides. Otherwise the VM starts on the other host but nobody can reach it. In my case a Hetzner vSwitch plus OPNsense CARP.
- VM IDs unique over both hosts
- Root SSH and ping between the hosts, ping to 1.1.1.1 / 9.9.9.9 / 8.8.8.8 or their IPv6 addresses. If the Proxmox firewall is on, allow SSH and ICMP between the hosts.
- Some box with Ansible that reaches both hosts as root via SSH key. Tested with ansible-core 2.19, only builtin modules.

## Setup

1. Inventory, see `inventory.example.ini`. The names you use there are the names for `failover_nodes`.
2. First run by hand and watch it:
   ```
   ansible-playbook -i inventory.ini pve-failover.yml -e failover_nodes=pve1:pve2
   ```
3. Every 5 minutes from cron on your Ansible box:
   ```
   */5 * * * * cd /path/to/pve-failover && ansible-playbook -i inventory.ini pve-failover.yml -e failover_nodes=pve1:pve2 >> /var/log/pve-failover.log 2>&1
   ```
   Any scheduler works (AWX, Semaphore, ...), it just has to run every 5 minutes.
4. Tag your VMs with `failover-replicate`.

`failover_nodes` has to be an extra var (`-e`), it's used for `hosts:`.

The first sync of a VM copies the whole disk, so check the free space on the other host and give it some time. After that only the changes go over.

### Where the copies go

By default the ZFS storage with the most free space. If you want a specific one, set it per host in the inventory:

```
pve2 ansible_host=192.168.1.12 ansible_user=root failover_storage=local-zfs
```

Once jobs exist they stay where they are.

## By hand

```
# move VM 100 to the other host now (clean shutdown, last sync, start there)
ansible-playbook -i inventory.ini pve-failover.yml -e failover_nodes=pve1:pve2 -e failover_action=failover -e failover_only_vmids=100

# move everything that runs on the wrong host back now
ansible-playbook -i inventory.ini pve-failover.yml -e failover_nodes=pve1:pve2 -e failover_action=failback
```

With both hosts up a moved VM goes back on the next scheduled run (failback), so `failover` by hand is more for testing.

## Check if it works

On the hosts:

```
pve-zsync list                    # jobs and last sync, state should be ok
crontab -l | grep pve-failover    # failover check every minute
journalctl -t pve-failover        # what the failover check did
ls /var/lib/pve-failover/         # what this host knows about the other one
```

## Test it

Do these with a VM that's not too important:

1. Shut the VM down in Proxmox. It should stay off after the next run.
2. Shut it down inside the guest. It should be running again after the next run.
3. Move it by hand with `failover_action=failover`. It runs on the other host, and after the next run it's back home.
4. Real outage: `poweroff` on one host, leave it off for more than 5 min. After 3 to 4 min the other host starts the copy (`journalctl -t pve-failover -f`). Power the host back on, the VM stays off there and moves back on the next run.

## Remove

1. Stop your schedule (cron), otherwise the next run sets everything up again
2. If a VM runs on the wrong host, run `failover_action=failback` first
3. Run:
   ```
   ansible-playbook -i inventory.ini pve-failover.yml -e failover_nodes=pve1:pve2 -e failover_action=remove
   ```

That removes the sync jobs, the copies, the replication snapshots, the tag (from the VMs and the list), the failover check and its files, and turns onboot back on. Both hosts have to be up. Left in place: the pve-zsync package and the SSH keys between the hosts.

Only one VM: just remove the tag, the next run cleans it up.

## Troubleshooting

- `unexpected path` from pve-zsync: an SSH login banner on the other host. The playbook hides it for the sync address, if you see it anyway check `/root/.ssh/config`.
- `No common base snapshot` / `destination has snapshots`: the VM was recreated or restored. The copy gets discarded and synced again on the next run, nothing to do.
- `disks on local (not ZFS), not replicated`: move the disk to ZFS.
- `does not start, back to standby` in `journalctl -t pve-failover`: the copy didn't start on the other host (bridge missing, not enough RAM). The job is turned on again, fix the cause.
- A sync fails (network, space): the run ends with an error, but starting and failback still happened before that.

## Things to know

- If the original host died, you lose what changed since the last sync (max. 5 min). Same as Proxmox HA with replication.
- Replication is not a backup. Delete something in the VM and it's gone on the copy 5 min later.
- After a failback the VM is replicated again in full, Proxmox only sends the changes.
- If the two hosts can't reach each other but both still have internet, both think the other one died and the VMs run twice. So give them more than one way to each other (LAN or vSwitch plus public address or VPN), the check pings all addresses of the other host.
- Proxmox resets a hung host with the hardware watchdog. This doesn't. A host that hangs for more than 3 min and then comes back can run a VM twice until the next run stops one.
- onboot is turned off for tagged VMs (Start at boot: No, like HA). The failover check on the host starts them about a minute after boot, unless the other host runs the copy. Removing the tag turns onboot back on.
- Don't tag the VM your Ansible box runs in (Semaphore, AWX, ...). Failback and the planned move would stop or migrate it in the middle of its own run.
- Domain controllers work, but think about it: a copy that is up to 5 min old is a USN rollback risk if something changed in AD in that time.
- Only tested with my two hosts so far.

## Files on the hosts

- `/usr/local/sbin/pve-failover` + root crontab entry: the failover check
- `/var/lib/pve-failover/`: what the host knows about the other one
- `/etc/cron.d/pve-zsync`: the pve-zsync jobs (cron date set to 31 Feb, Ansible runs the syncs)

## License

GPL-3.0
