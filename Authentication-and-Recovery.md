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

Dockgeek uses [Better Auth](https://www.better-auth.com/), **not Auth.js**. Unlike upstream Dockge, Dockgeek can load a custom Better Auth configuration via `BETTER_AUTH_CONFIG`. [Better Auth's Generic OAuth plugin](https://better-auth.com/docs/plugins/generic-oauth) supports OIDC discovery; OIDC discovery, sign-in, callback, and session creation have been tested with a local Pocket ID 2.7.0 instance and Dockgeek's installed Better Auth version. This is an integration example, **not** a built-in SSO button or a tested public Pocket ID deployment. LDAP requires a separate integration or an LDAP-to-OIDC bridge.

Create a Pocket ID OIDC client with redirect URI `https://dockgeek.example.com/api/auth/callback/pocket-id` and copy its client ID and secret. Mount a custom config inside the Dockgeek container (for example `/app/pocket-id-auth.ts`) and set `BETTER_AUTH_CONFIG=/app/pocket-id-auth.ts`. In that file, use:

```ts
import { betterAuth } from "better-auth";
import { genericOAuth } from "better-auth/plugins";
import { appDatabase } from "/app/backend/auth";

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

Set `BETTER_AUTH_URL=https://dockgeek.example.com` and supply `POCKET_ID_CLIENT_ID` and `POCKET_ID_CLIENT_SECRET` privately (not in Git). Replace the discovery URL with your own Pocket ID issuer's URL. Keep the `email` scope: without it Pocket ID does not return the email required to create a Better Auth user. The [Pocket ID client instructions](https://pocket-id.org/docs/client-examples/blinko) describe the same callback and discovery pattern. To start sign-in, a custom UI can call `authClient.signIn.social({ provider: "pocket-id", callbackURL: "/" })` from Better Auth's client. Dockgeek's stock login page currently exposes **email/password only**, so setting the config alone does **not** add an OIDC login button. Retain email/password for admin bootstrap and recovery; do not remove it without implementing an alternative claim flow. An OIDC login creates a Better Auth user, but **does not grant Dockgeek administrator access**: the initial admin must still be claimed using the one-time `/setup?claim=...` URL while signed in. After bootstrap, the superadmin can promote the OIDC account from **Settings → Security**. Do not expose an unapproved sign-in route as administrator access.

## Recover administrator access

Run recovery **with the service stopped** and the same data volume mounted:

```bash
cd /opt/dockgeek
docker compose stop dockgeek
docker compose run --rm --no-deps dockgeek npm run reset-password
docker compose up -d
```

Open the claim URL printed by the recovery command within 15 minutes. This resets the administrator claim, **not** an existing Better Auth account password. It removes existing administrator and superadmin grants. Existing sessions cannot access Dockgeek until a new superadmin claims the instance again. Keep the printed link private.
