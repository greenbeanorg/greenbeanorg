# Andy Alexander — Linux Systems Administrator

Linux systems administrator with extensive production experience. I run a
multi-site environment at home and document it like production: what was built,
why that approach, what broke, and how to rebuild it.

**Portfolio: [greenbean.org](https://greenbean.org)** · [Resume](https://greenbean.org/resume/) · [LinkedIn](https://linkedin.com/in/andy-alexander-linux)

## Recent work

- **[Replaced the live router's drive and RAM with a 6.5-minute outage.](https://github.com/greenbeanorg/homelab-docs/blob/main/ROUTER-HOST-REBUILD-2026-12.md)**
  The first plan allowed 1 to 2 hours. The replacement was built and test-booted
  in advance, so only the hardware swap was left.
- **[Built internal DNS that keeps answering when a server dies.](https://github.com/greenbeanorg/homelab-docs/blob/main/AUTHORITATIVE-DNS.md)**
  PowerDNS and BIND, deployed by Ansible. Testing found a failover problem that
  the design had missed.
- **[Built a rolling patch run that stops itself.](https://github.com/greenbeanorg/homelab-docs/blob/main/ROLLING-PATCH-CANARY-2026-12.md)**
  In a lab, I broke the first server on purpose. The run stopped there, with 0 of
  453 requests failed.

## Repositories

| Repo | What it is |
| --- | --- |
| [homelab-automation](https://github.com/greenbeanorg/homelab-automation) | Ansible, Terraform and scripts, checked by CI: DNS, firewall policy, monitoring, patching, backups |
| [homelab-docs](https://github.com/greenbeanorg/homelab-docs) | The runbooks: design choices, test results, and what went wrong |

---

Ormond Beach, FL · open to remote Linux systems administration roles
