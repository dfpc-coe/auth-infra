<h1 align=center>TAK Auth Infra</h1>

<p align=center>Infrastructure to support LDAP based auth in TAK via <a href="https://goauthentik.io/">Authentik</a></p>

## Overview

This repository deploys [Authentik](https://goauthentik.io/) to AWS as the identity provider for a TAK deployment. It
is made of two CloudFormation stacks:

| Stack | What it runs |
| ----- | ------------ |
| Server | The Authentik server and worker, with their login page and OIDC clients |
| LDAP | The Authentik LDAP outpost that TAK Server binds to |

The server stack also sets up single sign on for three applications:

| Application | Section |
| ----------- | ------- |
| TAK Server | [TAK Server OIDC](#tak-server-oidc) |
| CloudTAK | [CloudTAK OIDC](#cloudtak-oidc) |
| COTAK Website (optional) | [COTAK Website OIDC](#cotak-website-oidc) |

## Deployment

### 1. Prerequisites

Deploy this stack first:

| Name             | Notes |
| ---------------- | ----- |
| `tak-vpc-<name>` | VPC & networking to place tasks in - [repo](https://github.com/dfpc-coe/vpc) |

You also need an ACM certificate that covers the subdomain Authentik is deployed to.

### 2. Install dependencies

```sh
npm install
```

The CloudFormation templates in `./cloudformation` are deployed with
[Deploy](https://github.com/openaddresses/deploy), which this step installs. It uses the AWS profiles in
`~/.aws/credentials`. Run `npx deploy` for help.

```
npx deploy create <stack>
npx deploy update <stack>
npx deploy info <stack> --outputs
npx deploy info <stack> --parameters
```

### 3. Create the Authentik server

```
npx deploy create <stack>
```

### 4. Configure the LDAP provider

Follow the Authentik documentation to
[create an LDAP provider](https://docs.goauthentik.io/docs/add-secure-apps/providers/ldap/generic_setup). You need
two values:

| Value | Where it comes from |
| ----- | ------------------- |
| LDAP service account | The server stack created the username and password as the Secrets Manager secret `coe-auth-<stack>/svc`. The [tak-ldap-service-account.yaml](docker/authentik-server/blueprints/tak-ldap-service-account.yaml) blueprint creates the account, see below |
| Outpost token (`AUTHENTIK_TOKEN`) | Authentik creates it for the outpost. Save it as the Secrets Manager secret `coe-auth-<stack>/authentik-ldap-token` |

The blueprint creates the `ldap-search` role and, when it does not exist yet, the service account with the
password of the secret and that role. Once an LDAP provider with the base DN `dc=ldap,dc=goauthentik,dc=io` exists
it also gives the role "Search full LDAP directory" on it, and changes nothing else on the provider. An account
that already exists is left alone: its password, roles and groups are not touched, and a new password in the
secret is not applied to it.

Blueprints apply when the worker starts and when their file or environment changes, so after creating the
provider by hand, apply `TAK - LDAP Service Account` again under Customization > Blueprints.

> [!WARNING]
> Give the LDAP provider its own bind flow, as the Authentik guide does. The
> [login blueprint](#login-page) refuses service accounts on `default-authentication-flow`, so a provider bound
> to that flow answers every bind of the service account with code 49.

### 5. Create the LDAP outpost

```
npx deploy create <stack> --template ./cloudformation/ldap.template.js
```

### 6. Verify LDAP

The LDAP stack creates an `ldap.<hosted-zone-name>` Route53 alias to the internal NLB. The outpost is exposed as LDAPS
only: TLS terminates on the NLB at port `636` with the VPC ACM certificate, and traffic is forwarded to the outpost on
port `3389`.

```
ldapsearch -x -H ldaps://ldap.<domain>:636 -D "cn=akadmin,ou=users,dc=ldap,dc=goauthentik,dc=io" -W -b "ou=users,dc=ldap,dc=goauthentik,dc=io" -s sub "(objectClass=person)" dn cn uid mail
```

More queries are under [LDAP query examples](#ldap-query-examples).

### Updating

When updating both stacks, update the server stack first and wait for it to finish. A restarting outpost reloads every
user and group from the server, and a server that is mid-deploy cannot absorb that load.

## Signing in

The [tak-login.yaml](docker/authentik-server/blueprints/tak-login.yaml) blueprint customizes Authentik's
`default-authentication-flow`. TAK Server, CloudTAK and the COTAK Website all sign users in through it.

### Login page

Username and password are on one page, and compatibility mode is on so that password managers find the fields.

| Parameter | Default | Notes |
| --------- | ------- | ----- |
| `LoginTitle` | `Log in` | Page heading |
| `LoginBackground` | blank | Background image URL. Blank leaves the current background unchanged |
| `LoginRecoveryURL` | blank | "Forgot password" link. Blank adds no link. Clearing it later does not remove the link |
| `LoginPasswordChangeURL` | blank | "Change password" redirect, for when another system owns the passwords. Blank keeps the Authentik form. Clearing it later does not remove the redirect |

The blueprint does not touch the brand, which holds the logo, favicon and CSS. With `COTAKWebsiteURL` set, the
[COTAK Website](#cotak-website-oidc) blueprints manage the brand.

### Passkeys

The passkey button opens the `tak-passkey` flow, which signs the user in without a password or a separate MFA step.
Users first enroll a passkey in their Authentik user settings.

To rename the button from "Use a security key", add this to the custom CSS of the brand:

```css
[data-ouia-component-id="passwordless"] {
    font-size: 0 !important;
}

[data-ouia-component-id="passwordless"]::before {
    content: "Log in with a passkey";
    font-size: 1rem;
}
```

### MFA

| Who | Rule |
| --- | ---- |
| Members of `authentik Admins` | MFA is required. A member with no device must set up a passkey or an authenticator app before the login completes |
| Everyone else | Asked for MFA only once they have enrolled a device |
| `akadmin` | Exempt. It stays password only, as the way back in if an admin's device is lost |

The blueprint does not change which device classes the MFA stage accepts.

### Machine and service accounts

Machine and service accounts have no web login. These are accounts whose type is a service account, or that have
`attributes.machine_user` set.

- Both login flows refuse them once the password or passkey has been accepted.
- The TAK Server, CloudTAK and COTAK Website applications refuse them too.
- Superusers are never refused at login.
- LDAP binds are unaffected, as long as the LDAP provider binds through its own flow and not
  `default-authentication-flow`.

## Applications

Each application has a client ID and secret that CloudFormation generates into Secrets Manager, and a blueprint that
creates its provider and application in Authentik.

Authentik re-applies a blueprint when its file or one of its environment variables changes. ECS only reads a secret
when a task starts, so after changing a secret, restart the Authentik worker and then update the application that uses
it.

### TAK Server OIDC

The server stack configures everything [tak-infra](https://github.com/dfpc-coe/tak-infra) needs to sign users in through
OIDC. Deploy this stack before a tak-infra release that has `EnableOIDC` set.

| What | Where |
| ---- | ----- |
| Client ID & secret | Secrets Manager secret `<stack>/tak-oidc`, generated by CloudFormation |
| `TAK Server OIDC` signing key | Generated in the Authentik database on first start by [tak_oidc](docker/authentik-server/tak_oidc/apps.py) |
| `TAK Server` provider & application | [tak-server-oidc.yaml](docker/authentik-server/blueprints/tak-server-oidc.yaml) blueprint |

The redirect URI is `https://<TAKServerSubdomain>.<hosted-zone-name>/login/redirect`.

After changing the secret, restart the Authentik worker and then TAK Server.

#### Signing key

TAK Server only checks the signature of a token. It does not check which provider or client the token was issued for.
The `TAK Server OIDC` key must therefore only sign for this provider and the [CloudTAK](#cloudtak-oidc) one.

#### TAK Server admins

Tokens from this provider carry the claim `tak_role: admin` for members of the `authentik Admins` group. TAK Server
reads that claim as its admin role.

- `akadmin` never receives the claim, because that account signs in without MFA.
- The CloudTAK provider shares the signing key and must never issue the claim.
- Access tokens last 15 minutes, so removing someone from the group takes effect at their next token refresh.
- Tokens carry no `groups` claim. TAK Server keeps the token in cookies and refuses more than 8 KB of headers, and
  it resolves groups through LDAP.

### CloudTAK OIDC

The server stack also creates the client that [CloudTAK](https://github.com/dfpc-coe/CloudTAK) signs users in with.

| What | Where |
| ---- | ----- |
| Client ID & secret | Secrets Manager secret `<stack>/cloudtak-oidc`, generated by CloudFormation |
| `CloudTAK` provider & `cloudtak` application | [cloudtak-oidc.yaml](docker/authentik-server/blueprints/cloudtak-oidc.yaml) blueprint |

The redirect URI is `https://<CloudTAKSubdomain>.<hosted-zone-name>/api/login/oidc/callback`.

In the CloudTAK login settings, enable OIDC SSO and enter:

| Setting | Value |
| ------- | ----- |
| OIDC Discovery URL | `https://auth.<hosted-zone-name>/application/o/cloudtak/.well-known/openid-configuration` |
| Client ID | `clientId` of the secret |
| Client Secret | `clientSecret` of the secret |

After changing the secret, restart the Authentik worker and update the client secret in CloudTAK.

#### Things to know

- **Shared signing key:** the provider signs with the `TAK Server OIDC` key. CloudTAK requests a user's TAK client
  certificate with their access token, and TAK Server has to accept it.
- **Usernames must be email addresses:** TAK Server names the user by `preferred_username` and CloudTAK by `email`. The
  certificate request fails when they differ, so the Authentik username of every user must be their email address.
- **Keep email changes off:** CloudTAK rejects a login whose `email_verified` claim is false, which is what the default
  Authentik `email` mapping sends. The blueprint adds a mapping that sends `true`, so keep "Allow users to change
  email" off in the Authentik system settings.

### COTAK Website OIDC

The COTAK website provisions the accounts in this Authentik and signs its own users in through it. This part is
optional: setting the `COTAKWebsiteURL` parameter (ie `https://cotak.gov`, no trailing slash) creates the website's
client and a brand for the Authentik host name. Left blank, which is the default, neither blueprint does anything.

| What | Where |
| ---- | ----- |
| Client ID & secret | Secrets Manager secret `<stack>/cotak-oidc`, generated by CloudFormation |
| `COTAK` provider & `cotak` application | [cotak-oidc.yaml](docker/authentik-server/blueprints/cotak-oidc.yaml) blueprint |
| Brand for `auth.<hosted-zone-name>` & `cotak-user-settings` flow | [cotak-brand.yaml](docker/authentik-server/blueprints/cotak-brand.yaml) blueprint |

The redirect URI is `<COTAKWebsiteURL>/auth/authentik/callback`. In the website's environment set:

| Setting | Value |
| ------- | ----- |
| `AUTHENTIK_OIDC_ISSUER` | `https://auth.<hosted-zone-name>/application/o/cotak/` |
| `AUTHENTIK_OIDC_CLIENT_ID` | `clientId` of the secret |
| `AUTHENTIK_OIDC_CLIENT_SECRET` | `clientSecret` of the secret |

After changing the secret, restart the Authentik worker and update the client secret in the website's environment.

#### Things to know

- **Signing key:** the provider signs with the `authentik Self-signed Certificate` key, because the website verifies
  RS256 only.
- **Who can sign in:** the application admits only accounts with the `cotak_id` attribute the website writes, so
  `akadmin` and other accounts made in Authentik cannot sign in to the website.
- **Logging out:** logging out of the website ends the Authentik session without the screen that TAK Server and
  CloudTAK show. When an Authentik session ends, back-channel logout at
  `<COTAKWebsiteURL>/auth/authentik/backchannel-logout` ends the website's session for that user.
- **Brand:** the brand sets the title and takes the logo, favicon and login background from the website. Custom CSS
  added in the admin interface is lost when the blueprint applies again, so add rules to the blueprint.
- **User settings:** the user settings flow offers only the locale, because the website is the record of each
  account's name, email and username.

## Operations

### Server image

The server image copies [user_settings.py](docker/authentik-server/user_settings.py) to `/data/user_settings.py`, which
the Authentik server and worker load on startup. It enables the Django BCrypt password hashers for imported passwords.

### Media storage

Authentik media is stored in S3 per the [S3 storage guide](https://docs.goauthentik.io/sys-mgmt/ops/storage-s3/).

- The server stack creates a `<stack>-<region>-media` bucket, KMS encrypted with all public access blocked.
- A CORS rule allows `GET` from `https://auth.<hosted-zone-name>`.
- The bucket is retained on stack delete.
- The stack sets `AUTHENTIK_STORAGE__BACKEND`, `AUTHENTIK_STORAGE__S3__REGION` and
  `AUTHENTIK_STORAGE__S3__BUCKET_NAME` on the server and worker containers. There is no access key: the ECS task role
  carries the bucket permissions.

### Autoscaling

The server ECS service uses target-tracking autoscaling at 60% CPU and 75% memory.

- The minimum task count follows `EnvType`: 2 in prod, 1 otherwise.
- `ServerAutoScalingMaxCapacity` bounds the maximum.
- Stack updates leave the running task count to the autoscaler.

### LDAP query examples

List every user:

```
ldapsearch -x -H ldaps://ldap.<domain>:636 -D "cn=<username>,ou=users,dc=ldap,dc=goauthentik,dc=io" -W -b "ou=users,dc=ldap,dc=goauthentik,dc=io" -s sub "(objectClass=person)" dn cn uid mail
```

List the groups a user belongs to:

```
ldapsearch -x -H ldaps://ldap.<domain>:636 -D "cn=<username>,ou=users,dc=ldap,dc=goauthentik,dc=io" -W -b "ou=groups,dc=ldap,dc=goauthentik,dc=io" -s sub "(member=cn=<username>,ou=users,dc=ldap,dc=goauthentik,dc=io)" dn cn description
```
