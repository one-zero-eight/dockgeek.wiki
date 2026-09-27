# Authentication and Recovery

Dockgeek uses Better Auth in the same container. On first start, get the administrator claim URL from `docker compose logs dockgeek` and open it within 15 minutes. If it expires before an admin is claimed, restart Dockgeek and check the logs for a new link:

```bash
docker compose restart dockgeek
docker compose logs dockgeek
```

Set `BETTER_AUTH_URL` to your external origin if the URL in the logs must point to a different host. Keep your persistent data directory: it contains `auth.db` and the generated `better-auth-secret` (unless you set `BETTER_AUTH_SECRET` explicitly). Back up both; losing the secret invalidates sessions. Configure other authentication settings with `BETTER_AUTH_*` keys.

## Grant administrator access

The first person to use the one-time claim URL becomes the **superadmin**. Only the superadmin can open **Settings → Security → Administrator accounts** to view registered accounts and promote another account. Promotion grants administrator access to projects, agents, settings, terminals, and files, but **administrators cannot promote other users**. There is currently no limited user role: a new account has no Dockgeek access until promoted. Confirm the person's identity before granting access; the promoted user should sign in again (or reload) to establish an authorized connection.

On upgrade, if there is exactly one administrator, that account becomes superadmin. If there are multiple existing administrators, no account is automatically selected; promotion remains unavailable until access is re-established with the offline `npm run reset-password` recovery procedure below. Recovery removes all existing admin grants and creates a new one-time claim URL, so plan to re-promote the intended administrators afterward.

## OIDC sign-in example (Pocket ID)

Dockgeek uses [Better Auth](https://www.better-auth.com/). Unlike upstream Dockge, Dockgeek can load a custom Better Auth configuration via `BETTER_AUTH_CONFIG`. [Better Auth's Generic OAuth plugin](https://better-auth.com/docs/plugins/generic-oauth) supports OIDC discovery; OIDC discovery, sign-in, callback, and session creation have been tested with a local Pocket ID 2.7.0 instance and Dockgeek's installed Better Auth version.

Create a Pocket ID OIDC client with redirect URI `https://dockgeek.example.com/api/auth/callback/pocket-id` and copy its client ID and secret. Mount a custom config inside the Dockgeek container (for example `/app/pocket-id-auth.ts`) and set `BETTER_AUTH_CONFIG=/app/pocket-id-auth.ts`. In that file, use:

```ts
import { betterAuth } from "better-auth";
import { genericOAuth } from "better-auth/plugins";
import { appDatabase } from "/app/backend/auth";

export const dockgeekLoginProviders = [{ id: "pocket-id", label: "Pocket ID" }];

export default betterAuth({
    database: appDatabase(),
    baseURL: process.env.BETTER_AUTH_URL,
    secret: process.env.BETTER_AUTH_SECRET,
    emailAndPassword: { enabled: true },
    plugins: [genericOAuth({ config: [{
        providerId: "pocket-id",
        clientId: process.env.POCKET_ID_CLIENT_ID!,
        clientSecret: process.env.POCKET_ID_CLIENT_SECRET!,
        scopes: ["openid", "profile", "email"],
        discoveryUrl: "https://id.example.com/.well-known/openid-configuration",
    }] })],
});
```

Set `BETTER_AUTH_URL=https://dockgeek.example.com` and provide `POCKET_ID_CLIENT_ID` and `POCKET_ID_CLIENT_SECRET` privately (not in Git). Replace the discovery URL with your Pocket ID issuer's URL. Keep the `email` scope; Better Auth needs the returned email to create a user. The [Pocket ID client instructions](https://pocket-id.org/docs/client-examples/blinko) describe the callback and discovery pattern.

The `dockgeekLoginProviders` export adds a Pocket ID button to the login and initial setup pages; its ID must match the Generic OAuth `providerId`. Remove it if you want to provide your own sign-in UI instead. Password sign-in remains available while `emailAndPassword.enabled` is `true`. An OIDC user has no Dockgeek administrator access by default. The first user can sign in with Pocket ID and claim access using the one-time `/setup?claim=...` URL; afterward, the superadmin can promote users in **Settings → Security**.

## Recover administrator access

Run recovery **with the service stopped** and the same data volume mounted:

```bash
cd /opt/dockgeek
docker compose stop dockgeek
docker compose run --rm --no-deps dockgeek npm run reset-password
docker compose up -d
```

Open the claim URL printed by the recovery command within 15 minutes. This resets the administrator claim, **not** an existing Better Auth account password. It removes existing administrator and superadmin grants. Existing sessions cannot access Dockgeek until a new superadmin claims the instance again. Keep the printed link private.
