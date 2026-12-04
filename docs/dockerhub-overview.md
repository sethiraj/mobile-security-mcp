# mobsf-mcp

**Mobile app security scanning your AI agent can run.** An
[MCP](https://modelcontextprotocol.io) server for
[MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF), so Claude, Cursor,
VS Code, LangGraph, CrewAI or your own client can upload an Android or iOS app, scan it,
run it on a device, and read the findings as JSON.

```
docker pull sure4docker/mobsf-mcp
```

`linux/amd64` + `linux/arm64` · signed with cosign · SBOM + provenance · MIT

---

## Start in 60 seconds

Copy-paste the whole block. It brings up MobSF and this server together and generates both
secrets for you, so there is nothing to edit:

```bash
mkdir mobsf && cd mobsf
curl -O https://raw.githubusercontent.com/sethiraj/mobile-security-mcp/main/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/sethiraj/mobile-security-mcp/main/.env.example
sed -i.bak -e "s/^MOBSF_API_KEY=.*/MOBSF_API_KEY=$(openssl rand -hex 24)/" \
           -e "s/^MCP_AUTH_TOKEN=.*/MCP_AUTH_TOKEN=$(openssl rand -hex 16)/" .env && rm -f .env.bak
mkdir -p apks reports
docker compose up -d --wait
```

| | |
|---|---|
| MCP endpoint | `http://localhost:8080/mcp` |
| MobSF UI | `http://localhost:8000` (`mobsf` / `mobsf`) |
| Apps you want scanned | drop them in `./apks` |
| Reports | written to `./reports` |

Put an APK in `./apks`, then connect an agent.

## Connect your agent

**Claude Code** — one command:

```bash
claude mcp add --transport http mobsf http://localhost:8080/mcp \
  --header "Authorization: Bearer $(grep MCP_AUTH_TOKEN .env | cut -d= -f2)"
```

**Claude Desktop, Cursor, VS Code** — stdio, launched by the client itself. No token
needed, because nothing is listening on a port:

```json
{ "mcpServers": { "mobsf": {
  "command": "docker",
  "args": ["run","-i","--rm",
           "-e","MOBSF_URL=http://host.docker.internal:8000",
           "-e","MOBSF_API_KEY=<the MOBSF_API_KEY from your .env>",
           "-v","/absolute/path/to/apks:/data/apks",
           "-v","/absolute/path/to/reports:/data/reports",
           "sure4docker/mobsf-mcp:latest","--transport=stdio"] } } }
```

**Anything else** that speaks MCP over Streamable HTTP: point it at
`http://localhost:8080/mcp` with an `Authorization: Bearer <MCP_AUTH_TOKEN>` header.

## Then just ask

> Scan `/data/apks/myapp.apk` and summarise the high-severity findings

> Compare this release against the last one and tell me what got worse

> Is a device connected for dynamic analysis?

> Install the app on the emulator, exercise it, and tell me what it sends in the clear

The agent picks the tools itself. A scan comes back as findings with severity, file and
line, CWE and OWASP MASVS references, and a 0–100 security score:

```json
{
  "schemaVersion": "mobsf-mcp-report/v1",
  "summary": { "securityScore": 41, "findingCounts": { "high": 5, "warning": 2 } },
  "findings": [
    { "id": "static.manifest.app_is_debuggable", "severity": "high",
      "title": "Debug enabled for app",
      "standards": { "cwe": "CWE-919", "masvs": "MSTG-RESILIENCE-2" } }
  ]
}
```

Same schema for static and dynamic, so a pipeline reads one shape. `export_report` also
writes **SARIF 2.1.0** for GitHub code scanning.

## What it can do

**Static** — security score, findings, permissions, manifest, network config, hardcoded
secrets, trackers, certificate and code, sliced by section so a report never floods an
agent's context.

**App-centric views** that MobSF's own API has no endpoint for: find an app by name, list
every scanned version of it, and diff two releases.

**Dynamic**, on a connected Android device — installs and launches the app, exercises its
activities with screenshots, runs TLS and cleartext checks, reads logcat, and drives Frida
for API monitoring and SSL-pinning bypass.

**Housekeeping** — suppress a reviewed finding so it stops failing CI, read the source
behind a finding, and prune old scans (dry run by default).

> **Dynamic analysis needs a rooted device with a writable system** — an emulator started
> with `-writable-system`, or a rooted phone. It is not plug-and-play, and MobSF has a few
> sharp edges that the
> [setup guide](https://github.com/sethiraj/mobile-security-mcp/blob/main/docs/dynamic-analysis-setup.md)
> works through. Static analysis needs none of this.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `MCP_TRANSPORT` | `http` | `stdio` or `http`; a `--transport=` argument overrides it |
| `MOBSF_URL` | `http://localhost:8000` | Base URL of MobSF |
| `MOBSF_API_KEY` | none | MobSF REST API key, from MobSF's API Docs page |
| `MCP_AUTH_TOKEN` | none | Required in http mode; clients send `Authorization: Bearer <token>` |
| `MCP_HOST_PORT` | `8080` | Host port for the MCP endpoint; change it if 8080 is taken |
| `UPLOAD_DIR` / `REPORT_DIR` | `/data/apks` / `/data/reports` | Mounted input and output folders |

Against a MobSF you already run, skip compose entirely:

```bash
docker run -d -p 127.0.0.1:8080:8080 \
  -e MOBSF_URL=http://host.docker.internal:8000 \
  -e MOBSF_API_KEY=<your MobSF API key> \
  -e MCP_AUTH_TOKEN=<a token you choose> \
  -v "$PWD/apks:/data/apks" -v "$PWD/reports:/data/reports" \
  sure4docker/mobsf-mcp:latest
```

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Every scan fails with `HTTP 500 {"error": "'Attribute not found.'"}` | MobSF added database columns in a newer image and does not migrate an existing volume. `docker compose down -v` then up again — that clears MobSF's scan history, not your exported `./reports` |
| `the container name "/mobsf" is already in use` | A stack from another folder left containers behind. `docker rm -f mobsf mobsf-mcp mobsf-init`, then up again |
| `port is already allocated` on 8080 | Set `MCP_HOST_PORT=8090` in `.env` and point your client at the new port |
| Server exits immediately in http mode | `MCP_AUTH_TOKEN` is unset. It is required, by design; set it or pass `MCP_ALLOW_ANONYMOUS=true` |
| `device_status` reports no device | `MOBSF_ANALYZER_IDENTIFIER` is unset or wrong. Use `host.docker.internal:5555`, not `localhost`, from Docker |

## Tags

| Tag | What it is |
|---|---|
| `<version>` | a specific release, e.g. `1.0.0`; immutable |
| `latest` | the newest stable release |

Both are multi-architecture: `linux/amd64` and `linux/arm64`.

## Verifying this image

Signed by the GitHub Actions workflow that built it, so the signature identifies the
pipeline and the tag rather than whoever had push access to this account:

```bash
cosign verify sure4docker/mobsf-mcp:latest \
  --certificate-identity-regexp "^https://github\.com/sethiraj/mobile-security-mcp/\.github/workflows/release\.yml@refs/tags/v.*$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

An SBOM and build provenance are attached to the same manifest.

## Notes

- Runs as a non-root user. HTTP mode refuses to start without `MCP_AUTH_TOKEN`, uploads are
  size- and extension-limited, URL downloads refuse private addresses, and the MobSF API key
  is masked in every log line and error.
- **Not affiliated with the MobSF project.** This is an independent wrapper that talks to
  MobSF over its REST API. MobSF runs as its own container under its own licence (GPL-3.0);
  report MobSF bugs to the MobSF project and anything about this server below.
- **Only analyze apps you are authorized to test.**
- MIT licensed. Source, full tool list and documentation:
  **https://github.com/sethiraj/mobile-security-mcp**
