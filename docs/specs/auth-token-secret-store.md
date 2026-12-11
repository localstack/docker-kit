# Spec: LocalStack auth token from the sbx secret store

Status: draft, 2026-12-11

## Summary

Today the LocalStack auth token must be in the sandbox, and the agent can read
it. The Docker Sandboxes team asked if the kit can keep the token in the sbx
secret store. The sandbox then gets a placeholder, and the sandbox proxy puts
the real token into outgoing requests.

The kit cannot do this alone. LocalStack and lstk send the token in places
that the proxy does not change, and LocalStack uses the token value in the
container. Also, the LocalStack container does not send its requests through
the proxy path that adds credentials. This spec gives the changes that each
component must make so that the real token never enters the sandbox.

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

## How sbx adds credentials

Sources: the Docker Sandboxes documentation
([Credentials](https://docs.docker.com/ai/sandboxes/configuration/credentials/),
[Architecture](https://docs.docker.com/ai/sandboxes/architecture/),
[Troubleshooting](https://docs.docker.com/ai/sandboxes/troubleshooting/)),
the [credential@1 capability](https://github.com/docker/sandbox-kit-spec/blob/main/docs/spec/capabilities/com.docker.sandbox/credential@1.md)
of the kit specification, and `sbx secret set-custom --help` (sbx 0.55).

### Kit credential (credential@1)

A kit can declare the credential that it needs. The user binds a stored
secret to it. The kit cannot name where the secret is stored.

```yaml
capabilities:
  - type: com.docker.sandbox/credential@1
    config:
      service: localstack
      phase: runtime
      apiKey:
        name: LOCALSTACK_AUTH_TOKEN
        proxyManaged: true
        inject:
          - domain: api.localstack.cloud
            header: Authorization
            scheme: basic
            username: localstack
```

- With `proxyManaged: true`, the real value stays on the host. The variable
  in the sandbox holds a sentinel value. The v2 kit format sets the fixed
  value `proxy-managed`. The v3 specification says only that sbx should set a
  sentinel that is not empty.
- For a request to an `inject` domain, the proxy writes the header with the
  real value. The documentation says that the proxy "overwrites the auth
  header". It does not say if the proxy adds the header when the request does
  not have one.
- `scheme: basic` with `username` makes the proxy write a Basic header.
  sbx requires a `username` that is not empty. The platform API ignores the
  user name (see [Verified behaviour](#verified-behaviour)).
- Each `inject` domain must also be in the network allow list of the kit.
- The user must approve a binding for the credential. sbx asks only in a
  terminal. Without a binding, the sandbox starts without the credential.

### Custom secret (sbx secret set-custom, experimental)

- `sbx secret set-custom --host api.localstack.cloud --env LOCALSTACK_AUTH_TOKEN --value-stdin`
  stores the token on the host.
- In the sandbox, the variable holds a generated placeholder, for example
  `sbx-cs-<rand>`.
- For a request to a `--host` host, the proxy replaces the placeholder with
  the token, "only in request headers". The default headers are
  `Authorization`, `X-Api-Key`, `Api-Key`, `X-Auth-Token`, `Private-Token`,
  `X-Goog-Api-Key`, and `DD-API-KEY`.

### Rules for both

- The proxy does not change request bodies or URLs. It does not decode
  base64 header values.
- Only the forward proxy adds credentials. A client must use the forward
  proxy (`HTTPS_PROXY`). Traffic that goes through the transparent proxy does
  not get credentials. The troubleshooting page names "a process in a Docker
  container" as an example.
- The forward proxy ends TLS with its own certificate. Containers of the
  sandbox Docker Engine "don't inherit the sandbox's installed certificates".
  They must trust the proxy CA. The sandbox gives the CA as
  `PROXY_CA_CERT_B64`.
- Credentials are added only to HTTPS requests, by default.
- The proxy masks secret values in response headers and bodies. This is not
  a guarantee.

## Current token flow

| Component | Where the token goes | Works with a placeholder |
| --- | --- | --- |
| Emulator, license request | JSON body of `POST /v1/license/request` and `POST /v1/license/activate` (`credentials.token`) | No |
| Emulator, code decryption | The decryption key is `sha256(token + license signature)` (`AESLicenseV1SecretDecoder`, scheme `LS1.0`) | No |
| Emulator, token check | Format check with a regular expression and an MD5 checksum (`AuthToken.is_valid`) | No |
| Emulator, network path | lstk passes only `CI` and `LOCALSTACK_*` variables to the container, so the container has no `HTTPS_PROXY` and no proxy CA. Its requests use the transparent proxy. | No |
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
  (`filterHostEnv`)
- localstack-mcp-server `90240d6`: `src/lib/localstack/platform.client.ts`

## Verified behaviour

Tested on 2026-12-11 with sbx 0.55 and a local build of the kit.

Platform API, `GET /v1/cloudpods` from the host with a real token:

| Header | Status |
| --- | --- |
| None | 401 |
| `Authorization: Bearer <token>` | 401 |
| `Authorization: Basic base64(":" + token)` | 200 |
| `Authorization: Basic base64("localstack:" + token)` | 200 |
| `ls-api-key: <token>` | 200 |
| `Authorization: Basic base64(":proxy-managed")` and `ls-api-key: <token>` | 500 |

- The platform API resolves auth tokens from Basic, and it ignores the user
  name. A Bearer header goes to the Cognito provider, which rejects auth
  tokens.
- `ls-api-key` works only on the `compute`, `cloudpods`, `license`, and
  `activation` paths. The server checks Basic before `ls-api-key`, so a Basic
  header with a sentinel makes the request fail.
- `POST /v1/license/request` and `POST /v1/license/activate` read the token
  only from `credentials.token` in the body.

Code references: localstack-platform `226297f8`,
`localstack_platform/services/auth/providers.py`,
`localstack_platform/modules.py` (`provide_auth_manager`),
`localstack_platform/api/license.py`.

Kit credential in a sandbox:

- sbx sets `LOCALSTACK_AUTH_TOKEN=proxy-managed`, also when no binding
  exists.
- Without a binding, sbx shows warnings ("no binding authorizes localstack")
  and creates the sandbox. With `-e LOCALSTACK_AUTH_TOKEN=<value>`, the
  sandbox gets `<value>`.
- The real token is not in `/proc/*/environ`, `/etc`, `/opt`, or `/home`.
- lstk start fails with `License validation failed`, and `lskit-status`
  shows `failed`.
- `sbx secret set localstack` stores a service secret with that name. The
  binding goes in `~/.config/sbx/credentials.yaml`:

  ```yaml
  bindings:
    localstack:
      apiKey:
        domains:
          - api.localstack.cloud
  ```

## Required changes

### 1. Platform API: license endpoints read the token from the header

`POST /v1/license/request` and `POST /v1/license/activate` must take the
token from `Authorization: Basic` when the header is present, and ignore
`credentials.token` in the body. The body field stays for older clients. The
other endpoints already resolve the token from Basic.

With the kit credential, the proxy writes
`Basic base64("localstack:" + token)` and overwrites the header that the
client sent. So clients can keep their Basic header with the sentinel.

A custom secret (`sbx secret set-custom`) cannot do this. The proxy does not
find the placeholder in a base64 value. Use the kit credential.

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

The proxy masks secret values in responses. A license response must not
contain the token, or the proxy changes the response.

### 3. Emulator: send the token only in a header

- Send `Authorization: Basic base64(":" + value)` in the license request
  and the activation request. `<value>` is the value of
  `LOCALSTACK_AUTH_TOKEN`, real or sentinel. Do not put it in the body when
  the new scheme is used.
- Keep `Authorization: Basic` for Cloud Pods and other platform calls.
- Accept the sentinel in the token check. See
  [Sentinel value](#4-sentinel-value).
- Send requests to `api.localstack.cloud` through `HTTPS_PROXY` when it is
  set, and trust the CA bundle that `REQUESTS_CA_BUNDLE` (or a LocalStack
  setting) names. See [Kit](#7-kit) for how the kit sets these.

### 4. Sentinel value

lstk and the emulator check the token format before they use it. A sentinel
fails this check. lstk and the emulator must accept the sentinel and skip the
checksum for it.

- Accept the fixed value `proxy-managed`, which the v2 kit format uses.
- sbx 0.55 sets the same value for a v3 `proxyManaged` credential. The v3
  specification does not fix the value, so the Docker team must confirm that
  it stays `proxy-managed`.

When the value is a sentinel, lstk and the emulator must not log a format
error, and they must send the header as usual.

### 5. lstk

- Send `Authorization: Basic base64(":" + value)` in the license check
  before start, and do not put the token in the body.
- Keep `Authorization: Basic` for Cloud Pods, snapshots, and other platform
  calls. No change.
- Accept the sentinel (change 4).
- Pass the sentinel to the emulator container as `LOCALSTACK_AUTH_TOKEN`,
  as today.

### 6. LocalStack MCP server

- Keep `Authorization: Basic` for platform calls. No change.
- Pass the sentinel to the containers that it starts, as today.

### 7. Kit

Done:

- The kit declares the credential with `credential@1`, as in
  [Kit credential](#kit-credential-credential1): service `localstack`,
  variable `LOCALSTACK_AUTH_TOKEN`, `proxyManaged: true`, and an `inject`
  entry for `api.localstack.cloud` with Basic and the user name
  `localstack`. It is `optional: true`, so that the
  `-e LOCALSTACK_AUTH_TOKEN` flow continues to work without a binding.
- `docs/security.md` gives the commands that store and bind the token.
- Each `inject` domain is in the network allow list. Today this is only
  `api.localstack.cloud`. If a component sends the token to another host,
  add that host to both.

After changes 1 to 6 are released:

- Send the emulator traffic through the forward proxy. The kit config gives
  the container `HTTPS_PROXY`, `HTTP_PROXY`, and `NO_PROXY` from the sandbox,
  for example as `LOCALSTACK_*` variables or in the `[env.sandbox]` profile.
  `NO_PROXY` must keep `localhost`, `localhost.localstack.cloud`, and the
  other local names, so that traffic inside the sandbox does not go to the
  proxy.
- Give the container the proxy CA. A startup hook writes
  `PROXY_CA_CERT_B64` to a file, and the kit mounts the file into the
  container and points `REQUESTS_CA_BUNDLE` at a bundle that has the system
  CAs and the proxy CA. Keep the system CA bundle intact.
- Make the secret store the recommended setup in the README.
- Set the minimum LocalStack and lstk versions. `lskit-start` records a
  clear status when the token is a sentinel and the LocalStack image is
  older than the minimum version.
- Add a smoke test with the kit credential. It checks that LocalStack
  starts, that a Pro feature works, that `sbx policy log` shows the license
  requests on the forward proxy, and that the real token is not in the
  sandbox environment, in `docker inspect` of the emulator container, or in
  `/proc/*/environ`.

## Remaining risk

The proxy protects the token value. It does not stop the agent from using
the token. Each request from the sandbox to `api.localstack.cloud` through
the forward proxy gets the real token. The agent can call the platform API
with the permissions of the token, for example to read or delete Cloud Pods.

The change removes the risk that the token leaks out of the sandbox, for
example in a commit, a log, or an upload. After the sandbox is deleted, the
agent cannot use the token. `docs/security.md` must describe this limit.

## Compatibility

- Older emulators, lstk, and MCP server versions continue to send the token
  in the body or in a Basic header. The platform API continues to accept both.
- With an older client, a sentinel fails, and the license request returns
  an error. The kit status must point to the minimum versions.
- The `-e LOCALSTACK_AUTH_TOKEN` flow does not change.

## Acceptance criteria

- With the token bound to the kit credential and no
  `-e LOCALSTACK_AUTH_TOKEN`:
  - `lskit-status` shows `running`.
  - A Pro service (for example ECS or Lambda layers) works.
  - `lstk snapshot save` and a Cloud Pods call through the MCP server work.
  - The real token is not in the sandbox environment, in files, in process
    environments, or in emulator container configuration.
- With `-e LOCALSTACK_AUTH_TOKEN`, the current smoke test passes.

## Open questions

1. What does the emulator do with the token in the cached license check? Can
   it do this without the token value?
2. Does the proxy overwrite an `Authorization` header that the request
   already has, and does it add the header when the request has none? The
   Docker documentation says that it "overwrites the auth header". Test this
   with a binding: `curl` from the sandbox with a Basic sentinel header, and
   with no header, must both get 200 from `GET /v1/cloudpods`.
3. When a binding exists, does `-e LOCALSTACK_AUTH_TOKEN` still set the
   variable, or does the sentinel replace it?
4. Can the emulator container reach the forward proxy at the address in the
   sandbox `HTTPS_PROXY`, or does it need a different address?
5. Will the v3 sentinel stay `proxy-managed`?
6. Which team owns each change: platform API, licensing, emulator, lstk, MCP
   server?
