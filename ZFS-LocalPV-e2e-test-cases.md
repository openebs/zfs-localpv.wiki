# E2e test cases for ZFS-LocalPV

* ### Automated test cases into e2e-pipelines
   https://gitlab.openebs.ci/openebs/e2e-nativek8s/pipelines/

1. Validation of ZFS-LocalPV provisioner.
2. Provision and Deprovision of ZFS-volume with Percona-mysql application (File system: xfs,zfs,ext4)
3. Validation of ZFS-LocalPV snapshot and clone.(Application: Percona-mysql, File-systems: xfs,zfs,ext4)
4. Verification of the zvolume properties set via the storage-class.
5. Modification of zvolume properties after zvolume creation i.e. at runtime(File-system: xfs,zfs,ext4 and 
   Properties: compression,dedup)
6. ZFS volume resize test. (File-system: xfs,zfs,ext4) 
7. Install zfs-localpv provisioner in High Availability

* ### Manual test cases

1. Check for the parent volume; it should not be deleted when volume snapshot is present.
2. Test case for the scheduler to verify it is doing volume count based scheduling.

