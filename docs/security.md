# Security

This page tells you what the kit isolates, what it does not isolate, and why.

## Summary

| Asset | Protected | How |
| --- | --- | --- |
| Your host files and processes | Yes | The Docker Sandboxes microVM. The agent sees only the workspace that you mount. |
| Your AWS accounts | Partly | The sandbox gets no AWS credentials. The AWS tools point at LocalStack. The kit does not block AWS endpoints. |
| A LocalStack or other service on your host | Yes, with `sbx` 0.51 | The kit denies loopback names and loopback addresses at the sandbox proxy. `sbx` also refuses a name that resolves to a loopback address. |
| Your agent credentials | Yes | Docker Sandboxes keeps them on the host. The sandbox gets a placeholder. |
| Your LocalStack auth token | No, with `-e` | LocalStack needs the token in the sandbox today. The agent can read it. The kit declares the token for the `sbx` secret store, but LocalStack cannot start that way yet. |
| The sandbox, from files in the workspace | Partly | The agent runs code from the workspace, and a project lstk config runs at boot. The kit limits the images that a project config can start. |

## LocalStack auth token

The kit declares the token as a credential that the sandbox proxy manages
(`credential@1`, service `localstack`, `proxyManaged: true`). With this
setup, the token stays in the `sbx` secret store on your host. The sandbox
gets only the sentinel value `proxy-managed` in `LOCALSTACK_AUTH_TOKEN`.
The proxy writes the real token into outgoing requests to
`api.localstack.cloud`.

LocalStack cannot start with the sentinel today. Thus, the
[quick start](../README.md#quick-start) puts the token into the sandbox with
`-e LOCALSTACK_AUTH_TOKEN`. Use the secret store only to test the
proxy-managed setup.

### Keep the token in the secret store

1. Store the token on the host. Read it from standard input, so that it is
   not in your shell history:

   ```console
   $ printf '%s' "$LOCALSTACK_AUTH_TOKEN" | sbx secret set localstack
   ```

2. Create the sandbox in a terminal, without `-e LOCALSTACK_AUTH_TOKEN`:

   ```console
   $ sbx run --name ls-claude docker.io/localstack/sbx-localstack-claude:<version> .
   ```

3. Approve the `localstack` credential when `sbx` asks. `sbx` asks only in
   an interactive terminal. It writes the approval to
   `~/.config/sbx/credentials.yaml`:

   ```yaml
   bindings:
     localstack:
       apiKey:
         domains:
           - api.localstack.cloud
   ```

4. Make sure that the token is not in the sandbox. This command must print
   `proxy-managed`:

   ```console
   $ sbx exec ls-claude bash -c 'echo "$LOCALSTACK_AUTH_TOKEN"'
   ```

On each HTTPS request from the sandbox to `api.localstack.cloud` through
the forward proxy (`HTTPS_PROXY`), the proxy writes
`Authorization: Basic` with the user name `localstack` and the real token.
The platform API reads the token from the Basic header and ignores the user
name. It does not accept the token as `Bearer`.

The agent cannot read the token, but it can use it. Each request from the
sandbox to `api.localstack.cloud` gets the real token, so the agent can call
the platform API with the permissions of the token, for example to read or
delete Cloud Pods. After you delete the sandbox, the token is not available
to the agent.

To remove the token, run `sbx secret rm localstack`, and remove the binding
from `~/.config/sbx/credentials.yaml`.

Without a binding, `sbx` shows warnings that the `localstack` credential was
not injected, and it creates the sandbox. The credential is optional, so
`-e LOCALSTACK_AUTH_TOKEN` continues to work.

### Why LocalStack does not start with the sentinel

The proxy changes request headers only. It does not change request bodies,
and it does not decode base64 values. LocalStack uses the token in three
places that the proxy does not reach:

1. lstk and the emulator send the token in the JSON body of the license
   request to `api.localstack.cloud`. The license server reads it only from
   the body.
2. The emulator makes the key that decrypts LocalStack code from the token.
   A sentinel gives an incorrect key.
3. The emulator container does not send its traffic through the sandbox
   forward proxy.

With the sentinel, `lskit-status` shows `failed`, and the start log shows
`License validation failed`. The kit can start LocalStack with the token in
the secret store only after these changes to LocalStack and lstk:

- The license request takes the token from a request header.
- The license server gives a decryption key that does not come from the
  token.
- The emulator sends its license requests through the forward proxy, and it
  trusts the proxy CA.
- lstk and the emulator accept the sentinel in their token format checks.

[The auth token spec](specs/auth-token-secret-store.md) gives the details.

### Token in the sandbox

The token gets into the sandbox from `sbx run -e LOCALSTACK_AUTH_TOKEN`.
`sbx` stores it with the sandbox. The agent runs with `sudo` and Docker
access in the sandbox, so it can read the variable, the container
environment, or the process list.

Do these steps to limit the risk:

- Use a token that you can revoke without effect on your other work.
- Revoke the token if you think that it was exposed, for example in a commit
  or a log.
- Do not give the agent tasks that print or upload environment variables.
- Keep the network policy strict (see below). A strict policy limits where
  the agent can send data, but it does not remove all paths. Some hosts that
  the kits allow accept data from any client, for example the analytics and
  documentation search endpoints.

The agent context tells the agent not to print, log, or commit the token.
This is an instruction, not a control.

## Project lstk config

At boot, the kit starts LocalStack with the project config of lstk:
`.lstk/config.toml` in the workspace, or the file that `LSKIT_LSTK_CONFIG`
names. This file comes from the repository, and it runs before the agent
does anything. The image that it starts gets the auth token and the sandbox
Docker socket. Its env profiles also change what LocalStack does, for example
which extensions it installs.

The kit limits this:

- A project config can start only LocalStack images: `localstack/...` on
  Docker Hub, or `public.ecr.aws/localstack/...`. With another image, the
  start stops, and `lskit-status` shows `config-rejected`. To allow it,
  create the sandbox with `-e LSKIT_ALLOW_ANY_IMAGE=1`.
- The kit reads the file as TOML, and ignores the case of keys as lstk
  does, so each way to write an image counts. It refuses a file that is not
  valid TOML.
- To ignore `.lstk/config.toml`, create the sandbox with
  `-e LSKIT_IGNORE_PROJECT_CONFIG=1`. The kit then uses its own config.

The image check does not make an untrusted config safe, because the env
profiles still control LocalStack. Treat a project config like a script in
the repository. For a repository that you do not trust, set
`LSKIT_IGNORE_PROJECT_CONFIG=1`.

## AWS accounts

The kit sets `AWS_ACCESS_KEY_ID=test`, `AWS_SECRET_ACCESS_KEY=test`, and
`AWS_ENDPOINT_URL=http://localhost:4566`. The AWS CLI, the AWS SDKs,
Terraform, AWS CDK, and AWS SAM send requests to LocalStack.

The kit does not deny AWS endpoints, so that you can decide. With the
`allow-all` policy, the agent can connect to AWS endpoints, but it has no
valid credentials. If your workspace contains AWS credentials, for example in
a `.env` file, the agent can read them.

To block AWS endpoints for one sandbox, add deny rules:

```console
$ sbx policy deny network --sandbox ls-claude '**.amazonaws.com'
$ sbx policy deny network --sandbox ls-claude '**.aws.amazon.com'
```

## Services on the host

Through the sandbox proxy, loopback is the host. The host can run its own
LocalStack or other local services. `localhost.localstack.cloud` and its
subdomains resolve to `127.0.0.1`, so a client that sends these names to the
proxy reaches the host.

The kit does three things:

- It adds the LocalStack names to `NO_PROXY` and to the Java proxy bypass
  list, for agent shells, lstk, and the MCP server. These clients connect
  directly to the LocalStack in the sandbox.
- It denies `localhost`, `127.0.0.0/8`, `::1`, and `host.docker.internal` at
  the proxy. A request for these targets through the proxy gets HTTP 403.
- It allows `localhost.localstack.cloud` and `**.localhost.localstack.cloud`,
  because `sbx` resolves only the names that a rule allows. A direct
  connection to these names stays in the sandbox. Through the proxy, `sbx`
  checks the address that a name resolves to against the deny rules, so the
  rule for `127.0.0.0/8` refuses these names with HTTP 403.

Do not add the LocalStack names to the deny rules. `sbx` refuses the DNS
lookup of a name that a deny rule lists, and then no client in the sandbox or
in the LocalStack container can resolve the name.

The kit also allows `localstack.cloud`. LocalStack looks up this name to find
an upstream DNS server. Without it, the LocalStack DNS server does not start,
and the LocalStack names do not resolve in the LocalStack container or in the
containers that LocalStack starts, such as AWS Lambda functions.

With `sbx` 0.51, the address check also refuses other names that resolve to
`127.0.0.1`, such as `127.0.0.1.nip.io`, under the `allow-all` policy. An
earlier `sbx` matched names only, so use `sbx` 0.51 or later. If `sbx` uses
an upstream proxy that resolves the names, `sbx` checks the name only.

## Docker daemon setting

The sandbox template starts Docker with `GODEBUG=tarinsecurepath=0`. With
this setting, Go rejects a tar entry whose name is not a local path. The AWS
Lambda base images on `public.ecr.aws` have a directory entry with an empty
name, so Docker cannot pull them, and LocalStack cannot run Lambda functions.

The kit adds `/usr/local/bin/dockerd`, a small script that starts
`/usr/bin/dockerd` with `tarinsecurepath=1`, which is the Go default. The
setting applies to `dockerd` and to the processes that it starts:
`containerd`, which unpacks the layers with the containerd image store, and
the container shims. Other programs in the sandbox keep the template setting.
moby and containerd have their own checks that keep each path of a layer
inside the layer root, as in a standard Docker installation.

The script works only while the template starts `dockerd` through a `PATH`
lookup. The smoke test pulls a Lambda image to find a change.

## Network rules

The mixin allows these hosts on port 443. The agent kit adds the hosts that
the agent needs.

| Hosts | Used by |
| --- | --- |
| `api.localstack.cloud`, `analytics.localstack.cloud` | License activation and product events |
| `registry-1.docker.io`, `auth.docker.io`, `index.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com` | LocalStack image pulls |
| `public.ecr.aws`, `d2glxqk2uabbnd.cloudfront.net` | Lambda runtime images |
| `registry.terraform.io`, `releases.hashicorp.com` | Terraform providers and modules |
| `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org` | Packages for CDK apps, Lambda code, and tests |
| `github.com`, `api.github.com`, `codeload.github.com`, `objects.githubusercontent.com`, `raw.githubusercontent.com` | Source downloads and Terraform modules |
| `wings.crawlchat.app`, `us.i.posthog.com` | LocalStack MCP server: documentation search (CrawlChat) and analytics (PostHog) |

Kit allow rules add to your policy. Under the `allow-all` policy, they have
no effect. Under `balanced` or `deny-all`, they are the hosts that the
sandbox can reach. Organization policy can override them. Kit deny rules
(see [Services on the host](#services-on-the-host)) apply under every policy.
To see which requests the policy blocked, run `sbx policy log`.

## Third parties

The documentation tool of the LocalStack MCP server sends the search queries
of the agent to CrawlChat (`wings.crawlchat.app`). The MCP server sends usage
events to PostHog (`us.i.posthog.com`), unless `MCP_ANALYTICS_DISABLED=1` is
set. A query can contain text from your project.

## Telemetry

LocalStack, lstk, and the LocalStack MCP server send usage events by default.
To turn them off for a sandbox, pass these variables when you create it:

```console
$ sbx run -e LOCALSTACK_AUTH_TOKEN -e LOCALSTACK_DISABLE_EVENTS=1 \
    -e MCP_ANALYTICS_DISABLED=1 ...
```

Some LocalStack plans require telemetry. On these plans, LocalStack ignores
`DISABLE_EVENTS`.
