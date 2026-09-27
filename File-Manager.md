# File Manager

The file manager is disabled unless you configure an accessible root. Add a restricted bind mount and these settings to the existing Dockgeek service from [How to Install](How-to-Install):

```yaml
volumes:
  - /host/managed-files:/managed-files
environment:
  DOCKGEEK_FILE_MANAGER_ROOT: /managed-files
  DOCKGEEK_FILE_MANAGER_MAX_FILE_SIZE: "104857600"
```

This snippet supplements the existing Docker socket, data, and projects mounts; it does not replace them. Mount only the directory you want to make manageable. Do not point the file manager at the Docker socket or the entire host filesystem. Each [connected host](Multiple-Hosts) needs its own file manager root and mount.
