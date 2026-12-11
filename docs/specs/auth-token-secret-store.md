# Spec: LocalStack auth token from the sbx secret store

Status: draft, 2026-12-11

## Summary

Today the LocalStack auth token must be in the sandbox, and the agent can read
it. The Docker Sandboxes team asked if the kit can keep the token in the sbx
secret store. The sandbox then gets a placeholder, and the sandbox proxy puts
the real token into outgoing requests.

The kit cannot do this alone. LocalStack and lstk send the token in places
that the proxy does not change, and LocalStack uses the token value in the
container. This spec gives the changes that each component must make so that
the real token never enters the sandbox.

## Proposed model from Docker

The Docker Sandboxes team described the model:

- The kit defines the hosts that the sandbox can reach, and these include the
  host that authenticates the token.
- Applications in the sandbox get a proxy-managed value, not the token.
- The proxy adds the real token to the traffic as it goes through the proxy.
  The token never enters the sandbox.

The kit already allows `api.localstack.cloud:443` and
`analytics.localstack.cloud:443`. sbx network rules match host names, not
IP addresses, so the kit lists names. The changes below make LocalStack fit
this model.

## Goals

- The real token is not in the sandbox: not in the environment, files,
  process arguments, or container configuration.
- LocalStack starts, activates its license, and runs Pro features with the
  placeholder value.
- lstk, the LocalStack MCP server, and the kit tools work with the
  placeholder value.
- The `sbx run -e LOCALSTACK_AUTH_TOKEN` flow continues to work.

## Non-goals

- Offline images with a bundled license. They do not use the token.
- Docker Cloud Sandboxes. The kit supports only local sandboxes.
- Stop the agent from using the placeholder. See
  [Remaining risk](#remaining-risk).

## How sbx custom secrets work

Facts from `sbx secret set-custom --help` (sbx 0.55, experimental command):

- `sbx secret set-custom --host api.localstack.cloud --env LOCALSTACK_AUTH_TOKEN --value-stdin`
  stores the token on the host.
- In the sandbox, `LOCALSTACK_AUTH_TOKEN` holds a placeholder value.
- For a request to a host that `--host` names, the proxy replaces the
  placeholder with the token. It does this only in the request headers that
  `--header` names. The default headers are `Authorization`, `X-Api-Key`,
  `Api-Key`, `X-Auth-Token`, `Private-Token`, `X-Goog-Api-Key`, and
  `DD-API-KEY`.
- The proxy does not change request bodies, URLs, or encoded header values.
- `--placeholder` sets the placeholder value, or a template with `{rand}`.

## Current token flow

| Component | Where the token goes | Works with a placeholder |
| --- | --- | --- |
| Emulator, license request | JSON body of `POST /v1/license/request` and `POST /v1/license/activate` (`credentials.token`) | No |
| Emulator, code decryption | The decryption key is `sha256(token + license signature)` (`AESLicenseV1SecretDecoder`, scheme `LS1.0`) | No |
| Emulator, token check | Format check with a regular expression and an MD5 checksum (`AuthToken.is_valid`) | Only if the placeholder has a valid format |
| Emulator, Cloud Pods and other platform calls | `Authorization: Basic base64(":" + token)` | No |
| lstk, license check before start | JSON body of `POST /v1/license/request` | No |
| lstk, platform calls (Cloud Pods, snapshots) | `Authorization: Basic base64(":" + token)` | No |
| lstk, container start | Sets `LOCALSTACK_AUTH_TOKEN` in the emulator container | Yes, the value is passed through |
| MCP server, platform calls | `Authorization: Basic base64(":" + token)` | No |
| Kit, `lskit-start` | Checks that the variable is not empty | Yes |

Code references, at the commits checked for this spec:

- localstack-pro `5ec15bd81a`: `localstack-core/localstack/licensing/licensingv2.py`,
  `localstack-core/localstack/persistence/pods/remotes/remotes.py`,
  `localstack-pro-core/localstack/pro/core/utils/aws/aws_utils.py`
- lstk `9aa0dbd`: `internal/api/client.go`, `internal/container/start.go`
- localstack-mcp-server `90240d6`: `src/lib/localstack/platform.client.ts`

## Required changes

### 1. Platform API: accept the token in a header

`api.localstack.cloud` must accept the token as
`Authorization: Bearer <token>` on these endpoints:

- `POST /v1/license/request`
- `POST /v1/license/activate`
- each endpoint that accepts `Authorization: Basic` with the token today

When the header is present, the server uses the header and ignores
`credentials.token` in the body. The body field stays for older clients.

The proxy can replace a placeholder in `Bearer <placeholder>`, because the
placeholder is in the header value as plain text. It cannot replace a
placeholder in a Basic value, because base64 encodes it.

### 2. Licensing: a decryption key that does not need the token

The emulator must decrypt its code without the token value. Add a new
license secret scheme (for example `LS2.0`) that does not use the token to
make the key. The emulator asks for the new scheme in the license request,
and the server returns it. `LS1.0` stays for older emulators.

The code comment on `AESLicenseV1SecretDecoder` says that `LS1.0` is "mostly
obfuscation and not really a trust mechanism". The licensing owners must
confirm that a scheme without the token is acceptable.

The cached license check must also work without the token value (see
[Open questions](#open-questions)).

### 3. Emulator: send the token only in a header

- Send the token as `Authorization: Bearer <token>` in the license request
  and the activation request. Do not put it in the body when the new scheme
  is used.
- Use `Authorization: Bearer <token>` for Cloud Pods and other platform
  calls.
- Accept a placeholder in the token check. See
  [Placeholder format](#4-placeholder-format).
- Trust the sbx proxy CA for HTTPS requests to `api.localstack.cloud`. The
  proxy must read the request to change its headers. The emulator runs in a
  container of the sandbox Docker daemon, and that container does not have
  the sandbox CA bundle today (see [Open questions](#open-questions)).

### 4. Placeholder format

lstk and the emulator check the token format before they use it. A random
sbx placeholder fails this check. Choose one:

- A. Users set a placeholder that has the token format, with
  `--placeholder`. This needs no code change, but users must make a value
  with a valid checksum.
- B. lstk and the emulator accept a reserved prefix, for example
  `lsproxy-`, and skip the checksum for it. The kit documents
  `--placeholder 'lsproxy-{rand}'`.

Option B is recommended. It is clear in logs, and users do not make
checksums by hand.

### 5. lstk

- Send the token as `Authorization: Bearer <token>` in the license check
  before start, and do not put it in the body.
- Use `Authorization: Bearer <token>` for Cloud Pods, snapshots, and other
  platform calls.
- Accept the placeholder format from change 4.
- Pass the placeholder to the emulator container as `LOCALSTACK_AUTH_TOKEN`,
  as today.

### 6. LocalStack MCP server

- Use `Authorization: Bearer <token>` for platform calls.
- Pass the placeholder to the containers that it starts, as today.

### 7. Kit

After changes 1 to 6 are released:

- Document the setup in the README and in `docs/security.md`:

  ```console
  $ printf '%s' "$LOCALSTACK_AUTH_TOKEN" | sbx secret set-custom \
      --host api.localstack.cloud --env LOCALSTACK_AUTH_TOKEN \
      --header Authorization --placeholder 'lsproxy-{rand}' --value-stdin
  $ sbx run --name ls-claude -p 4566:4566 \
      docker.io/localstack/sbx-localstack-claude:<version> .
  ```

- Make sure that the network policy allows each host that gets the token,
  and that the secret uses the same hosts (`--host`). Today this is only
  `api.localstack.cloud`. If a component sends the token to another host,
  add that host to both.
- Set the minimum LocalStack and lstk versions. `lskit-start` records a
  clear status when the token is a placeholder and the LocalStack image is
  older than the minimum version.
- Keep the `-e LOCALSTACK_AUTH_TOKEN` flow.
- Add a smoke test with a placeholder. It checks that LocalStack starts, that
  a Pro feature works, and that the real token is not in the sandbox
  environment, in `docker inspect` of the emulator container, or in
  `/proc/*/environ`.
- Find out if the kit descriptor can declare the credential, so that sbx
  asks for it on the first run (see [Open questions](#open-questions)).

## Remaining risk

The placeholder protects the token value. It does not stop the agent from
using the token. Each request from the sandbox to `api.localstack.cloud` with
the placeholder gets the real token from the proxy. The agent can call the
platform API with the permissions of the token, for example to read or
delete Cloud Pods.

The change removes the risk that the token leaks out of the sandbox, for
example in a commit, a log, or an upload. After the sandbox is deleted, the
agent cannot use the token. `docs/security.md` must describe this limit.

## Compatibility

- Older emulators, lstk, and MCP server versions continue to send the token
  in the body or in a Basic header. The platform API continues to accept both.
- With an older client, a placeholder fails, and the license request returns
  an error. The kit status must point to the minimum versions.
- The `-e LOCALSTACK_AUTH_TOKEN` flow does not change.

## Acceptance criteria

- With the token in the sbx secret store and no `-e LOCALSTACK_AUTH_TOKEN`:
  - `lskit-status` shows `running`.
  - A Pro service (for example ECS or Lambda layers) works.
  - `lstk snapshot save` and a Cloud Pods call through the MCP server work.
  - The real token is not in the sandbox environment, in files, in process
    environments, or in emulator container configuration.
- With `-e LOCALSTACK_AUTH_TOKEN`, the current smoke test passes.

## Open questions

1. What does the emulator do with the token in the cached license check? Can
   it do this without the token value?
2. How does a container of the sandbox Docker daemon get the sbx proxy CA?
   Does the sandbox give a CA bundle path that the kit can mount into the
   emulator container?
3. Does the proxy change headers for traffic from containers of the sandbox
   Docker daemon, or only for traffic from sandbox processes?
4. Can a v3 kit declare a custom secret (host, variable, header), so that sbx
   asks the user for the token on the first run?
5. Which team owns each change: platform API, licensing, emulator, lstk, MCP
   server?
6. Is the proxy-managed value from the Docker model the same as the
   `set-custom` placeholder, or a fixed value such as `proxy_managed`? A
   fixed value affects the choice in
   [Placeholder format](#4-placeholder-format).
