# exprez-uptime

An outside-in uptime probe for [exprez.com](https://www.exprez.com).

Every 10 minutes, GitHub Actions checks that the site answers from outside its
own infrastructure:

| Check | Passes when |
| --- | --- |
| `GET /api/health` | responds `200` **and** the body reports `"healthy"` |
| `GET /` | responds `200` |
| `GET /login` | responds `200` |
| TLS certificate | more than 14 days before expiry |

A transient failure is retried once after 30 seconds, so a deploy or a dropped
packet does not raise an alarm. If a check still fails, the workflow run fails
and GitHub emails the repository owner.

## Why this lives in its own public repository

A health check that runs on the machine it monitors dies with that machine, and
silence then looks exactly like health. This one runs on GitHub's
infrastructure, so it survives the host it watches, and its alert path does not
depend on the monitored site's mail stack.

It is **public** because public repositories get unlimited free Actions
minutes, which makes a 10-minute schedule free. That is only acceptable because
the probe holds no secrets and reads no private data — it requests pages any
visitor can already load.

> **Do not add secrets to this repository.** If a future check needs
> credentials, it does not belong here.

## Maintenance

`keepalive.yml` pushes one empty commit a month. GitHub disables scheduled
workflows in repositories with no activity for 60 days, and a monitor that
turns itself off is worse than no monitor at all.

If the probe is ever disabled anyway, GitHub emails the owner with a link to
re-enable it — or run:

```bash
gh workflow enable uptime.yml --repo kamalhussain/exprez-uptime
```

To check the site manually from outside your own network:

```bash
gh workflow run uptime.yml --repo kamalhussain/exprez-uptime
```
