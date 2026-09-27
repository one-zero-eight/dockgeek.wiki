# Multiple Hosts

Dockgeek can connect to another Dockgeek instance as an agent to manage Compose projects on that Docker host. The agent connection is a beta feature.

1. Install and configure Dockgeek on the target host, with its own Docker socket, data directory, and projects directory.
2. On the **target** instance, open **Settings → Security → Agent credentials**. Create a key with a label and the target hostname and port (for example `agent.example.com:5001`). Copy the key when displayed; it will not be shown again.
3. On the **primary** instance, open the dashboard's **Dockgeek Agent** section and choose **Add Agent**. Enter the target URL (including `http://` or `https://`), the agent key, and an optional name.
4. Confirm that the agent reports online and that its projects appear. You can revoke its key in the target instance's Security settings.

Ensure the primary instance can reach the target over the network. Do not publish an unprotected agent endpoint or share its key; use TLS when connecting over untrusted networks. Configure the [file manager](File-Manager) separately on each host if needed.
