# Talaan

**A lightweight LDAPv3 + SCIM directory server that remembers everything.**

*Talaan* (Tagalog: a register, a record book) keeps every change in an append-only log. You can
search the directory **as it was at any moment**, see **who changed an entry and when**, and
**restore to any point in time**, from any normal LDAP client. One small Rust binary, no
database to install.

- **Real LDAP and SCIM on one store:** bind (simple, SASL PLAIN, EXTERNAL), indexed search, rename,
  Password Modify, LDAPS/StartTLS, referrals; SCIM 2.0 with PATCH for Entra ID and Okta.
- **Grows with you:** read replicas, a Raft cluster with automatic failover, several domains, access
  rules, login lockout and rate limits.
- **Works with your tools:** checked against real Keycloak, SSSD, Gitea, Grafana, Authentik and
  Nextcloud; forward auth for API gateways; a web UI; an MCP server for AI assistants.
- **Easy to move to and away from:** `talaan-migrate` brings OpenLDAP, 389-DS, FreeIPA and Active
  Directory, with their password hashes (AD users set a new one), and takes everything out again.

**[Documentation](https://talaan-dev.github.io/docs/)** ·
[Quick start](https://talaan-dev.github.io/docs/guides/first-steps.html) ·
[Where we are now](https://talaan-dev.github.io/docs/about/where-we-are.html) ·
[Releases](https://github.com/talaan-dev/talaan/releases)

```sh
docker run -p 3389:3389 -p 8080:8080 -e TALAAN_ADMIN_PASSWORD=change-me-please \
  ghcr.io/talaan-dev/talaan
helm install talaan oci://ghcr.io/talaan-dev/charts/talaan --set suffix='dc=example\,dc=org'
cargo install talaan
```

## Repositories

| | |
|---|---|
| [talaan](https://github.com/talaan-dev/talaan) | the server binary and CLI; start here |
| [talaan-core](https://github.com/talaan-dev/talaan-core) | the directory model and use cases (no I/O) |
| [talaan-store-redb](https://github.com/talaan-dev/talaan-store-redb) | the event log and indexes on redb |
| [talaan-ldap](https://github.com/talaan-dev/talaan-ldap) · [talaan-api](https://github.com/talaan-dev/talaan-api) · [talaan-scim](https://github.com/talaan-dev/talaan-scim) | LDAPv3, the HTTP API, SCIM 2.0 |
| [talaan-replica](https://github.com/talaan-dev/talaan-replica) · [talaan-raft](https://github.com/talaan-dev/talaan-raft) | read replicas; a Raft cluster with failover |
| [talaan-web](https://github.com/talaan-dev/talaan-web) · [talaan-mcp](https://github.com/talaan-dev/talaan-mcp) · [talaan-gateway](https://github.com/talaan-dev/talaan-gateway) | the web UI, the MCP server, forward auth for API gateways |
| [talaan-web-tailwind](https://github.com/talaan-dev/talaan-web-tailwind) | the optional modern web UI: an org chart (with a time slider for directory managers), and each person's own page and password change |
| [talaan-proxy](https://github.com/talaan-dev/talaan-proxy) · [talaan-metrics](https://github.com/talaan-dev/talaan-metrics) · [talaan-webhook](https://github.com/talaan-dev/talaan-webhook) · [talaan-otel](https://github.com/talaan-dev/talaan-otel) | PROXY protocol, Prometheus metrics, CloudEvents webhooks, OpenTelemetry |
| [talaan-migrate](https://github.com/talaan-dev/talaan-migrate) | move in from OpenLDAP, 389-DS, FreeIPA, AD or LDIF (and out) |
| [helm-charts](https://github.com/talaan-dev/helm-charts) · [talaan-e2e](https://github.com/talaan-dev/talaan-e2e) · [docs](https://github.com/talaan-dev/docs) | the Helm chart, end-to-end and integration tests, the documentation |

Apache-2.0. Questions: [Discussions](https://github.com/talaan-dev/talaan/discussions) · bugs: [issues](https://github.com/talaan-dev/talaan/issues) · [contributing](https://github.com/talaan-dev/.github/blob/main/CONTRIBUTING.md) · [security](https://github.com/talaan-dev/.github/blob/main/SECURITY.md).
