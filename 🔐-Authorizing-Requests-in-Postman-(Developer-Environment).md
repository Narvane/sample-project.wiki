
# 🔐 How to Authorize Requests in Postman (DEV)

This page shows **exactly** how to request and forward a Keycloak access token from Postman so your calls to the micro‑services in **sample‑project** work in the developer environment.

---

## 1. Add the `keycloak` Alias to `/etc/hosts`

Keycloak runs inside Docker and is exposed internally as **keycloak**.  
Your Spring resource‑servers verify the JWT’s `iss` claim (`http://keycloak:8080/realms/sample-project-realm`).  
If your workstation can’t resolve that hostname, the backend rejects the token.

### Edit the hosts file

    # macOS / Linux
    sudo nano /etc/hosts           # use any editor you prefer

    # Windows (run as Administrator)
    notepad C:\Windows\System32\drivers\etc\hosts

Append:

    127.0.0.1   keycloak

Save and close.  
You should now be able to open `http://keycloak:8080` in the browser.

---

## 2. Default DEV Credentials

| Item          | Value      | Notes          |
| ------------- | ---------- | -------------- |
| **User**      | narvane    | DEV only       |
| **Password**  | 123        | DEV only       |
| **Realm**     | sample-project-realm | all envs |
| **Client ID** | postman    | public client (DEV only) |

> **Production:** the account above is **not** provisioned. Use real users through the normal IAM flow.

---

## 3. Configure OAuth 2.0 in Postman

1. Create / open the request you want to test, e.g.  
   `GET http://localhost:8085/api/users/test-auth`
2. Go to **Authorization** tab → **Type** = **OAuth 2.0** → click **Get New Access Token**.
3. Fill in:

| Field | Value |
| ----- | ----- |
| Token Name | keycloak-token |
| Grant Type | Password Credentials |
| Access Token URL | http://keycloak:8080/realms/sample-project-realm/protocol/openid-connect/token |
| Client ID | postman |
| Client Secret | *(leave blank)* |
| Username | narvane |
| Password | 123 |
| Scope | openid |
| Client Authentication | Send as Basic Auth header |

4. Click **Get Token** → **Use Token**.  
5. Ensure *Add authorization data to* **Request Headers** is selected.  
   Postman will now insert `Authorization: Bearer <JWT>` automatically.

---

## 4. Token Lifetime & Re‑use

* Default dev token lifetime: **5 minutes**.  
  After expiry you will receive **401 Unauthorized**. Click **Refresh Token** or request a new one.
* If you test multiple collections, store the values in a **Postman environment** (`{{kc_host}}`, `{{kc_user}}`, …).

---

## 5. Troubleshooting

| Symptom | Likely Cause | Fix |
| ------- | ------------ | --- |
| `invalid_grant` while requesting token | Wrong user / password / client ID | Re‑check the dialog fields |
| `invalid_token` / `issuer is not valid` from backend | Workstation can’t resolve **keycloak** | Verify `/etc/hosts` entry |
| Always 401 from service | Token expired | Refresh or get a new token |
| `keycloak:8080` unreachable | Container down / port not mapped | `docker ps` & confirm `-p 8080:8080` |

---

## 6. Production Notes

* The `/etc/hosts` trick is **only** for local development. CI, staging, and prod use real DNS / service discovery.
* The public client **postman** and test user **narvane** exist **only in DEV**.  
  Production uses confidential clients and real users.