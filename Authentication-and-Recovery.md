# Authentication and Recovery

Dockgeek uses Better Auth in the same container. On first start, get the administrator claim URL from `docker compose logs dockgeek` and open it within 15 minutes. If it expires before an admin is claimed, restart Dockgeek and check the logs for a new link:

```bash
docker compose restart dockgeek
docker compose logs dockgeek
```

Set `BETTER_AUTH_URL` to your external origin if the URL in the logs must point to a different host. Keep your persistent data directory: it contains `auth.db` and the generated `better-auth-secret` (unless you set `BETTER_AUTH_SECRET` explicitly). Back up both; losing the secret invalidates sessions. Configure other authentication settings with `BETTER_AUTH_*` keys.

## Recover administrator access

Run recovery **with the service stopped** and the same data volume mounted:

```bash
cd /opt/dockgeek
docker compose stop dockgeek
docker compose run --rm --no-deps dockgeek npm run reset-password
docker compose up -d
```

Open the claim URL printed by the recovery command within 15 minutes. This resets the administrator claim, **not** an existing Better Auth account password. Existing sessions cannot access Dockgeek until an admin claims the instance again. Keep the printed link private.
