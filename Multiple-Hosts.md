# Multiple Hosts

Dockgeek can connect to another Dockgeek instance as an agent to manage Compose projects on that Docker host. The agent connection is a beta feature.

1. Install and configure Dockgeek on the target host, with its own Docker socket, data directory, and projects directory.
2. On the **target** instance, open **Settings → Security → Agent credentials**. Create a key with a label and the target hostname and port (for example `agent.example.com:5001`). Copy the key when displayed; it will not be shown again.
3. On the **primary** instance, open the dashboard's **Dockgeek Agent** section and choose **Add Agent**. Enter the target URL (including `http://` or `https://`), the agent key, and an optional name.
4. Confirm that the agent reports online and that its projects appear. You can revoke its key in the target instance's Security settings.

## GitOps on an agent

The Git checkout, persisted Git credentials, and SSH `known_hosts` (if using SSH) must be available on the **target instance** that owns the projects. In the primary instance's **Settings → Security → Git credentials**, select that agent before configuring repository credentials.

**Known baseline issue:** the source at `833bd63964f3487f490a26486786f2d412400253` rejects signed forwarded GitOps in its outer proxy. A local correction was verified against two real instances; it must be included in your installed target code/image. The shared secret alone does not repair an older build. See [live findings](GitOps#findings-and-release-caveats).

For forwarded GitOps, set the same private `DOCKGEEK_GITOPS_PROXY_SECRET` of at least 32 bytes on the primary and target, separately from the agent key and authentication secret, then recreate the services. An agent key alone does not authorize GitOps: the primary forwards a signed, short-lived, single-use administrator delegation. Keep clocks synchronized and use TLS. Direct local administrator actions on the target do not require this proxy secret. See [GitOps](GitOps#multiple-hosts) for details.

Ensure the primary instance can reach the target over the network. Do not publish an unprotected agent endpoint or share its key; use TLS when connecting over untrusted networks. Configure the [file manager](File-Manager) separately on each host if needed.
