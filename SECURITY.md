# Security policy

This policy covers every repository in the [talaan-dev](https://github.com/talaan-dev) organization:
the Talaan server, its `talaan-*` crates, the Helm chart, the web UIs and the docs.

## Supported versions

Security fixes go into the latest release only. Please upgrade to it before reporting, and tell us if
the problem is still there.

| Version | Supported |
|---|---|
| Talaan 0.5.x (the latest patch release) and the Helm chart that ships it | ✅ |
| Talaan 0.4 and older | ❌ upgrade to 0.5.x |

When 0.6.0 is released, 0.6.x becomes the supported line, and 0.5.x gets fixes for High and Critical
issues for 3 months after that.

Published advisories, with what to do for each: [Security advisories](https://talaan-dev.github.io/docs/reference/security-advisories.html).

## Report a vulnerability

**Please don't open a public issue, discussion or pull request for a security problem.**

Report it privately through GitHub: open the repository where you found it (if unsure,
[talaan-dev/talaan](https://github.com/talaan-dev/talaan)), go to **Security → Report a vulnerability**, and
fill in the form. Only the maintainers see it.

Helpful to include:

- the version (`talaan --version`, or the image tag or chart version) and how you run it;
- what an attacker needs (network access, a login, a particular access rule);
- steps or a small test that shows it;
- what you think the impact is.

## What to expect

Talaan is maintained by a small team, so these are targets, not guarantees:

- **Acknowledgement** within 3 working days.
- **A first assessment** (whether we can reproduce it, and how severe it is) within 7 working days.
- **A fix** in a release as soon as it's ready, usually within 30 days for High and Critical issues,
  and in the next regular release otherwise. We tell you before it's published.
- **An advisory** (GHSA, with a CVE when GitHub assigns one) when the fix is released, listing the
  affected and fixed versions and what users should do. With your permission, it credits you.

Please keep the details private until the fix and the advisory are out. If you think we're taking too
long, say so in the report thread.

## Scope

In scope: anything in this organization's code, images and chart, including the default
configuration. That includes what an ordinary user, or a user the access rules give broad rights, can
do beyond what the documentation says they may, and a single request (or a few) that exhausts memory,
CPU or connections.

Out of scope: problems that need the configured admin, the API token or the cluster secret (they are
all equivalent to the admin), or control of the host; denial of service through traffic volume alone
(use rate limits and a load balancer); and reports from automated scanners without a demonstrated
impact.

## Safe harbour

We won't pursue good-faith research that follows this policy, avoids privacy violations and service
disruption, and gives us time to fix the problem before it's made public.
