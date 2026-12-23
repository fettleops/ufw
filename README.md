# ufw

A [fettle](https://fettleops.sh) package for ufw, the firewall of Ubuntu and
Debian: the `firewall` role sets a host's firewall up whole, and the kinds it
is made of, `allow`, `defaultPolicy` and `status`, are there for roles that
open a port of their own.

## Using it

Name the package in your project's `fettle.hocon`, and record it with
`fettle get`:

```hocon
dependencies {
  ufw { git = "github.com/fettleops/ufw", version = "0.1.0" }
}
```

```fettle
import ufw.{allow, firewall}

/* The web server opens its own ports, beside the firewall role's rules. */
role webServer()
  package "nginx"
  allow "80/tcp"
  allow "443/tcp"

group web
  host web1 at "203.0.113.10"

apply web as h ->
  firewall(["from 10.0.0.0/8 to any port 9100 proto tcp"])
  webServer()
```

The first run on web1 installs ufw, keeps its default policies (incoming
traffic dropped, outgoing allowed, routed traffic dropped), adds the rule
that lets SSH in and the one for the Prometheus node exporter, switches the
firewall on, and then opens the web server's ports. This example is the
project in `examples/web`, which uses the package from this repository with
`ufw { path = "../.." }`; `fettle check` there checks it.

## The firewall role

```fettle
role firewall(
  allowed: [string] = [],
  ssh: string? = "OpenSSH",
  incoming: string = "deny",
  outgoing: string = "allow",
  routed: string = "deny",
  ipv6: bool = true,
  present: bool = true,
)
```

| Parameter | Default | Meaning |
|---|---|---|
| `allowed` | `[]` | Rules that let traffic in, in ufw's words (see `allow`) |
| `ssh` | `"OpenSSH"` | The rule that keeps SSH open, added first; `none` adds none |
| `incoming` | `"deny"` | Policy for incoming traffic no rule matches |
| `outgoing` | `"allow"` | Policy for outgoing traffic |
| `routed` | `"deny"` | Policy for traffic routed through the host |
| `ipv6` | `true` | Whether ufw filters IPv6 too (`IPV6=` in `/etc/default/ufw`) |
| `present` | `true` | `false` switches the firewall off |

A policy is `allow`, `deny` (the packet is dropped) or `reject` (it is refused
with an answer).

On every run, in this order, the role:

1. installs the `ufw` package;
2. sets `IPV6=` in `/etc/default/ufw`, before any rule, as ufw adds a rule for
   IPv6 too only while it is `yes`;
3. sets the three default policies with `ufw default`;
4. adds the `ssh` rule, then each of `allowed`;
5. switches the firewall on with `ufw --force enable`, and reloads it when
   step 2 changed the file;
6. starts the `ufw` service and enables it at boot.

The SSH rule is in place before the firewall is switched on, so a run never
cuts off the session it works through. `OpenSSH` is the application profile
the `openssh-server` package installs, port 22; where sshd listens on another
port, give that port (`ssh = "2222/tcp"`). With `ssh = none`, SSH is open only
if `allowed` says so.

Rules are added, never taken away: a rule dropped from `allowed` stays on the
host. To remove one, declare it with `present = false` (see `allow`).

With `present = false` the role installs ufw if it is missing, switches the
firewall off (`ufw disable`) and stops and disables the `ufw` service, so the
host filters nothing. The package, its policies and its rules stay, and
`present = true` puts the same firewall back.

## The kinds

### allow

```fettle
allow "443/tcp"
allow "from 10.0.0.0/8 to any port 5432 proto tcp"
allow "8080/tcp"
  present = false
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The rule, as `ufw allow` takes it |
| `present` | `true` | `false` deletes the rule (`ufw delete allow …`) |

A rule is an application profile (`OpenSSH`, `WWW Full`; `ufw app list`
lists them), a port and protocol (`443/tcp`, `60000:61000/udp`), or a full
rule (`from 192.0.2.0/24 to any port 22 proto tcp`). It is in place when
`ufw show added` lists it as `ufw allow <rule>` (a profile name with a space
in single quotes), so write it as that command prints it. A rule ufw writes
another way (`proto tcp from any to any port 80` is listed as
`ufw allow 80/tcp`) never converges, and the run fails it with `did not
converge`. ufw adds and deletes the rule for IPv6 as well while
`IPV6=yes`. A rule is added whether the firewall is on or off.

### defaultPolicy

```fettle
defaultPolicy "incoming"
  policy = "reject"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | `incoming`, `outgoing` or `routed` |
| `policy` | — | `allow`, `deny` or `reject` |

It reads `/etc/default/ufw` and runs `ufw default <policy> <direction>`, which
writes that file and reloads the firewall when it is on.

### status

```fettle
status "active"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | `active` (on) or `inactive` (off) |

It reads `ufw status` and runs `ufw --force enable` or `ufw disable`. Its
action `reload` (`ufw reload`) puts a changed `/etc/default/ufw` into effect;
fire it with `on <resource> -> reload`. Put the rule that lets SSH in before
`status "active"`: `--force` answers ufw's warning that enabling may cut off
SSH, which fettle has no terminal to answer.

Every kind probes with ufw or its files, so on a host without ufw the plan
waits for a `package "ufw"` declared before it, and probes again once it is
installed.

## Distributions

Tested on Debian 12, Ubuntu 24.04 and Ubuntu 26.04. Any Debian or Ubuntu
release that packages ufw, with systemd, works the same way.

## License

ISC; see [LICENSE](LICENSE).
