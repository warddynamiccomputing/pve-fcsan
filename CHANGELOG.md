# Changelog

The Debian changelog (`debian/changelog`) is the authoritative history; this is
the readable summary.

## 1.8.2
- Fixed on Proxmox VE 9.3: the API, GUI panel and cluster-wide operations
  failed because Proxmox VE now uses `/nodes/{node}/san` for its own SAN view
  (#30). The pve-fcsan API moved to **`/nodes/{node}/fcsan`** on every Proxmox
  VE version. Upgrade all nodes together, reload the browser with Ctrl+F5 and
  update scripts that call the old path.
- `pvesan-integrate status` and `apply` now check that the API is really
  registered, and fail with the reason if it is not.

## 1.8.1
- Releases now come with a `SHA256SUMS` file and a signed build-provenance
  attestation, so you can check a `.deb` came from this repository's CI
  (see [SECURITY.md](SECURITY.md#verifying-a-download)).
- CI: GitHub Actions pinned to commit SHAs and kept current by Dependabot;
  builds run with a read-only token; `make lint` adds shellcheck and
  perlcritic.
- Sysfs directory listings are sorted explicitly before being returned (no
  change in behaviour).

## 1.8.0
- GUI: new **Datacenter → Storage → SAN / Fibre Channel** entry with the
  cluster-wide tabs (Datastores, Snapshots, Disaster recovery, Arrays,
  Fabrics) and all nodes at once: LUNs with a column per node showing its
  paths, and Paths, Adapters, Performance and Health with a Node column.
  Offline or unreachable nodes are named above the table. The node panel
  (Node → Disks) keeps only the node's own tabs.
- GUI: the path count column (active / total paths) is rendered from numbers
  only. Not exploitable before (the server counts the paths itself), now
  safe even if a bad value ever reached it.

## 1.7.1
- Security: array and switch connections now accept only the pinned
  certificate. Before, a certificate signed by any CA the node trusts was
  accepted too, for any host name, so someone able to intercept the
  management network could capture array or switch credentials. Connections
  are HTTPS only, redirects are not followed and replies are limited to
  64 MiB.
- Security: every GUI grid column is HTML-encoded. Before, text reported by
  arrays, switches and devices (volume names, SCSI vendor and model, fabric
  symbolic names) was rendered as markup, so a device on the fabric could run
  script in an administrator's browser session.
- DR import skips malformed guest records from the replica's metadata and
  does not take over hookscripts; raw QEMU `args` are kept and reported.

## 1.7.0
- Automatic FC zoning on Brocade (FOS REST API, 8.2.1+) and Cisco MDS
  (NX-API) fabrics. New `pvesan fabric add/set/remove/list/status` registers
  one switch per fabric (or VSAN / virtual fabric) with a pinned certificate;
  `status` lists every logged-in port and which node or array it belongs to.
  `pvesan array zone-plan` shows, per fabric, the single-initiator zones that
  pair each node port with the array ports on that fabric, and
  `pvesan array zone` creates or extends them, adds them to the zone set and
  activates it. Fabrics with an open zoning change, or saved but inactive
  changes, are refused; a failed change is aborted on the switch. In the GUI,
  adding an array offers to zone it; Arrays > Auto-zone and a new Fabrics tab.
- IBM Spectrum Virtualize and InfiniBox report their FC target ports, so the
  zoning hints and automatic zoning know them.

## 1.6.1
- IBM Spectrum Virtualize: snapshot copies and restores now copy in the
  background at FlashCopy copy rate 100 (64 MiB/s) instead of 50 (2 MiB/s,
  about 6 days for 1 TiB), and the new array setting `copy-rate` (1 to 150)
  changes it, from the CLI or the GUI.

## 1.6.0
- New array driver: HPE Primera, Alletra 9000 and 3PAR StoreServ (`hpe-3par`)
  through the Web Services API (WSAPI). The cluster is a host set of hosts
  with persona 2 (Generic-ALUA), each volume is exported to the host set
  with one LUN, and pools are CPGs. Array snapshots are virtual copies;
  datastores on several volumes are snapshotted through a volume set,
  copies are online physical copies and restore promotes the virtual copy.
  Requests checked against HPE's python-3parclient and OpenStack Cinder's
  3PAR driver.
- New array driver: HPE Alletra 5000 / 6000 and Nimble Storage (`hpe-nimble`),
  using the NimOS REST API on port 5392. The cluster is one FC initiator
  group; volumes are presented through access control records. Array
  snapshots, copies (clones) and restores; datastores on several volumes are
  snapshotted through a volume collection and its snapshot collections.
- New array driver: Dell Unity XT (`dell-unity`), using the Unisphere
  Management REST API. Unity has no host groups, so every node is one Unity
  host with its FC initiators and each LUN's host access lists all of them.
  Array snapshots: LUN snapshots, copies as thin clones, restore; datastores
  on several LUNs are snapshotted through a consistency group (rollback
  only, Unity cannot thin-clone a group member).
- iSCSI provisioning: an array setting `protocol` (`fc`, `iscsi` or `both`;
  API, `pvesan array add/set --protocol`, the array dialog) chooses whether
  the nodes' FC WWPNs, their iSCSI initiator names
  (`/etc/iscsi/initiatorname.iscsi`) or both are registered on the array.
  Registering an iSCSI array logs every node in to the array's target
  portals (`sendtargets` discovery, `node.startup=automatic`, idempotent),
  so provisioning works end to end on iSCSI.
- iSCSI host registration and target portals for Pure FlashArray, IBM
  Spectrum Virtualize, Dell PowerStore, INFINIDAT InfiniBox, NetApp ONTAP
  (igroup protocol `iscsi` or `mixed`), NetApp E-Series, Hitachi VSP (iSCSI
  target ports) and Dell PowerMax (iSCSI port group). Fujitsu ETERNUS
  reports iSCSI host registration as not supported yet.
- Node-local iSCSI steps: `pvesan iscsi status`, `pvesan iscsi login
  <portal>`, `pvesan array iscsi-login <array>` for all nodes. Logged-in
  portals are recorded in the cluster config and restored at boot by
  `pvesan-sync.service` (`pvesan iscsi restore`), also on nodes that join
  later. Array status and hosts list show IQNs.
- Array snapshots on NetApp ONTAP: snapshots of the LUN's own FlexVol,
  copies as FlexClones, restore of the FlexVol to a snapshot; ONTAP's own
  scheduled snapshots are not listed. Single-LUN datastores only.
- Array snapshots on IBM Spectrum Virtualize (FlashSystem, SVC): FlashCopy
  snapshots (thin targets, no background copy), several volumes at one point
  in time through a FlashCopy consistency group, copies fed from a snapshot
  in the background, restore with a reverse FlashCopy.
- Dell PowerStore: datastores on several volumes are snapshotted at one
  point in time through a write-order consistent volume group, and restored
  as a group.
- Pure FlashArray: the replication schedule's own snapshots no longer show
  in the datastore's snapshot list.
- Hardening: `fc-discard` uses the LVM plugin's own background discard
  (`on-volume-remove=discard=1`) where it exists, so large disks are
  discarded outside the 60 s storage lock.
- `fcsanvol` disks release their LUN on a node when the VM stops or
  migrates away (`fc-keep-luns` keeps them); the GUI can add an
  `fcsanvol` storage (Arrays, Per-disk storage).
- Containers can be restored from a snapshot copy, in place or into a new
  ID, like VMs.
- Snapshot copies and DR imports are seen by the other nodes only after
  `vgimportclone`, so they never see duplicate PVs.
- Experimental: replication and disaster recovery. Replicate an array
  datastore to a partner array as one consistent group (`pvesan dr enable`,
  Pure FlashArray protection group targets with a replication schedule and
  target retention), send a replica now, and see the newest complete
  replica and its age (`pvesan dr status`, Disaster recovery tab).
- Guest configs travel with the data: the configs of every guest with disks
  on a protected datastore and its recovery plan are written onto the
  datastore (LV `pvesan-dr-meta`, two checksummed slots) every 15 minutes
  by `pvesan-dr.timer` and before every replica.
- Recovery plans: the order guests start in at the DR site, with a delay
  after each (`pvesan dr set-plan`).
- DR site: list replicas (`pvesan dr replicas`), test failover (a copy of a
  replica under `<storage>-drtest`, guests with new MACs and identity and
  their links down; `pvesan dr cleanup` removes it), failover (guests keep
  their identity), an optional VM ID offset, and `pvesan dr import` for
  LUNs promoted on any array by hand.
- Planned failover from the primary site: shut the guests down in reverse
  plan order, write their configs, unmount the datastore and send a final
  replica (`pvesan dr prepare-failover`).

## 1.5.0
- Array snapshots of datastores (Pure FlashArray, INFINIDAT InfiniBox, Dell
  PowerStore): take, list and delete from the new Snapshots tab, the
  `pvesan snapshot` commands or the API. Datastores on several volumes are
  snapshotted at one point in time (Pure protection group, InfiniBox group
  snapshot).
- Mount a snapshot as a read-only copy datastore (clone, map,
  `vgimportclone` under a new name) and restore one VM from it, over its
  disks or into a new VM ID; remove the copy afterwards.
- Roll a whole datastore back to a snapshot in place, with every guest
  stopped and the volume group deactivated on all nodes.
- Snapshot schedules with retention (`pvesan-snapshot.timer`, one node per
  run through a claim in the cluster lock).
- Weekly automatic space reclaim per datastore (`pvesan-reclaim.timer`) and
  the `fc-discard` storage option to UNMAP a VM disk when it is deleted.
- Other drivers report array snapshots as not supported yet.
- Array view per datastore: pool capacity and use, volume provisioned and
  written space, data reduction and array alerts (Pure; InfiniBox and
  PowerStore partly), cached in the cluster filesystem.
- I/O rates per LUN (IOPS, throughput, latency, utilisation) from the
  multipath maps' block statistics: Performance tab, `pvesan iostats`.
- Datastore → VMs list and the datastore, LUNs and array volume of each disk
  of a guest (`pvesan datastore guests`, `pvesan guest <vmid>`).
- Path health on every node (missing LUN, dead, fewer paths than seen
  before) and array problems (pool over threshold, array alerts, failed
  array calls), sent once through Proxmox VE notification targets by the
  new `pvesan-monitor.timer`; Health tab.
- `no_path_retry` per LUN; LUNs provisioned on IBM FlashSystem, NetApp ONTAP
  and InfiniBox get 12 checks (about one minute) instead of queueing
  forever. Per-array defaults are documented.
- New nodes are registered on arrays automatically (`auto-register`); hosts
  of removed nodes can be removed (Pure, InfiniBox, PowerStore).
- Zoning hints: which array ports each node's adapters are logged in to.
- Experimental: storage type `fcsanvol`, one array volume per VM disk (Pure
  FlashArray). Disk snapshots, rollback, templates, linked clones and resize
  are array operations; a node scans only the disk's LUN number when it
  activates it; `fc-max-luns` guards LUN limits.

## 1.4.0
- New array driver: Fujitsu ETERNUS DX S5 / AF S3 (`fujitsu-eternus`), using the
  ETERNUS RESTful API on port 5665 (firmware V11L40 or later).
- README: array drivers are optional.

## 1.3.1
- Fail-safe integration: if pve-fcsan fails to load, only its own API and GUI
  panel are disabled; the rest of the Proxmox VE API and GUI keep working.
  Upgrading replaces the 1.3.0 line automatically.
- `pvesan-integrate status` checks that the API module loads and flags an
  outdated line.

## 1.3.0
- New array drivers: Dell PowerStore, Dell PowerMax / VMAX (Unisphere),
  NetApp ONTAP, NetApp E-Series, Hitachi VSP.
- Vendor settings on arrays: `system-id`, `svm`, `portgroup`, `srp`, `slo`,
  `target-ports`.
- Provisioning reads the WWID after mapping where the array only reports it
  then (Hitachi).

## 1.2.2
- Pure: JSON body on host-group and connection creation; free space from
  `total_used`.

## 1.2.1
- InfiniBox: unmap by LUN number, approve every change request, FC port type
  `fc`, more robust paging.

## 1.2.0
- Array drivers for Pure Storage FlashArray and INFINIDAT InfiniBox; shared
  driver base class.

## 1.1.0
- Array integration (IBM FlashSystem / Spectrum Virtualize): add arrays with a
  pinned certificate, register the cluster, provision / grow / delete
  datastores on the array, link existing datastores.

## 1.0.3
- `pvesan` exits non-zero when a cluster task fails.

## 1.0.2
- Fix cluster-wide operations (the per-node calls lost their arguments).

## 1.0.1
- Fix configuration sync on fresh nodes, API path clash, driver name for
  qla2xxx, link-down fabric name.

## 1.0.0
- Initial release: `fcsan` storage plugin, REST API, `pvesan` CLI, GUI panel,
  cluster-wide multipath alias and policy management.
