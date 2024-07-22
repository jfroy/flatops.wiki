### CloudnativePG

- Update `.spec.backup.barmanObjectStore.serverName` and `.spec.bootstrap.recovery.source` to restore from Cloudflare R2.

CloudnativePG backups may be broken because the Ceph object store secret did not exists when the pod started. Restarting the pod will fix backups.

### etcd

- Restore etcd from Cloudflare R2 backup. See https://www.talos.dev/v1.7/advanced/disaster-recovery/#recovery

### volsync

- Volsync doesn't clean up temp volumes after the volume populator has ran.

    `task volsync:cleanup cluster=kantai`
