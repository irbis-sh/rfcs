---
rfc: 0004
title: System-wide DNS filtering
project: zen
type: feature
authors:
  - anfragment
status: draft
discussion: https://github.com/irbis-sh/rfcs/pull/5
tracking:
start-date: 2026-12-24
---

# System-wide DNS filtering

## Summary

This RFC introduces an opt-in mode in which Zen acts as the DNS server for the whole system. Zen checks every lookup against the blocking rules, then forwards it to the DoH server chosen in [RFC 0003](./0003-dns-resolver.md)'s **Encrypted DNS** setting, or to the network's DNS servers. A small privileged helper on each OS binds the DNS sockets, points the system's DNS at Zen, and restores it as soon as Zen stops.

The OS still resolves multicast names (mDNS, LLMNR), VPN split domains and hosts-file entries itself.

## Motivation

**Apps outside the proxy.** The proxy only sees apps that honour the system's PAC setting, mostly browsers. Other apps, OS services and command-line tools connect directly, so their trackers and telemetry go unfiltered. Hosts sent `DIRECT` by the PAC script, such as the user's exclusions, aren't filtered either.

**Plaintext DNS.** RFC 0003 encrypts only the proxy's lookups. Every other app still asks the network's DNS server in plaintext, so the network sees most of the domains the machine contacts.

DNS-level blocking is coarse: it blocks or allows a whole hostname, and knows nothing of the page or the app. But it covers every app that uses the system resolver, which is nearly all of them.

## Impact

### Settings

A new switch, **Filter DNS for all apps**. Turning it on for the first time installs the helper:

- **macOS**: Zen registers the helper and opens System Settings → General → Login Items & Extensions (Login Items on macOS 13 and 14), where the user allows it. A standard user needs an administrator's name and password.
- **Windows**: a UAC prompt.
- **Linux**: a password prompt from pkexec.

Turning the switch off restores system DNS but leaves the helper installed, so turning it on again needs no prompt.

While the switch is on but DNS filtering isn't active, the setting says why:

- The helper isn't installed or approved, or doesn't support this version of Zen. See [Updates](#updates).
- Another user is logged in. See [Several users](#several-users).
- Another program is using port 53. This is usually a local DNS resolver, such as unbound or dnscrypt-proxy. The message suggests stopping it.
- A VPN handles every lookup ahead of Zen: on macOS, one that claims every domain, such as Tailscale with MagicDNS or the WireGuard app; on Linux, one with its own `~.` route.
- Windows: Group Policy sets DNS rules ("Your organisation manages DNS on this computer").
- Linux: systemd-resolved isn't running, is older than 249, or `/etc/resolv.conf` doesn't point at its stub, `127.0.0.53`; or another drop-in adds a global DNS server next to Zen's.

The **Encrypted DNS** setting from [RFC 0003](./0003-dns-resolver.md) combines with the new switch as follows:

| Encrypted DNS | Filter DNS for all apps | Result |
| --- | --- | --- |
| Off | Off | As before RFC 0003. |
| A DoH server | Off | As in RFC 0003: the proxy's lookups go over DoH, other apps' lookups are unchanged. |
| Off | On | Zen filters every app's lookups and forwards the rest to the network's DNS servers, unencrypted. The proxy's CNAME check now works too, since these answers include CNAME records. |
| A DoH server | On | Zen filters every app's lookups and sends the rest over DoH. |

### On upgrade

The switch is off, so nothing changes until the user turns it on.

### Platform requirements

- **macOS**: 13 or later, which is Zen's minimum.
- **Windows**: 10 or 11.
- **Linux**: systemd-resolved 249 or later, with `/etc/resolv.conf` pointing at its stub, as on default Ubuntu and Fedora installs. No supported Ubuntu, Debian or Fedora release ships an older one: Ubuntu 22.04 has 249. NixOS isn't supported: its system configuration is declarative, so the helper would need a NixOS module rather than a pkexec install.

### Performance and resources

- Each lookup that misses the OS's cache adds a round trip over loopback.
- systemd-resolved doesn't cache answers from servers on loopback, so on Linux Zen's cache is the only one.
- The helper's memory and CPU use are negligible. On Windows it runs from boot; elsewhere, only while Zen is connected.

## Design

### Overview

```mermaid
flowchart LR
    apps[Apps] --> os["OS resolver<br/>mDNSResponder, DNS Client,<br/>systemd-resolved"]
    os -->|"mDNS, LLMNR"| lan[Local network]
    os -->|VPN split domains| net
    os -->|everything else| server

    subgraph zen[Zen]
        server[DNS server] --> filter[Filter]
        server --> resolver[Resolver + cache]
        proxy[HTTP proxy] --> resolver
        resolver --> doh[DoH client]
        resolver --> plain[Plain DNS client]
    end

    helper["Helper<br/>root or SYSTEM"] -.->|"sockets, lease"| server
    helper -.->|DNS settings| os
    doh --> dohs[DoH server]
    plain -->|"local and VPN names, fallback,<br/>Encrypted DNS off"| net["DNS servers of the<br/>network and VPNs"]
```

### DNS server

The server listens on UDP and TCP on `127.0.0.1:53`, on sockets passed in by the helper. On Linux, this address is clear of the stubs systemd-resolved runs on `127.0.0.53` and `127.0.0.54`.

It handles every query type and forwards DNS messages whole. RFC 0003's resolver answers only `A` and `AAAA`, which is enough for the proxy but not for other apps. When a query uses EDNS, so does the answer. Otherwise systemd-resolved stops using EDNS with Zen's server, which limits its UDP answers to 512 bytes.

#### Filtering

A DNS lookup only includes a name, with no page, path or resource type. So only rules that block a whole host take part: those whose pattern is a host alone, such as `||tracker.example^`, with no modifiers or only `all` or `important`. Zen stores hosts-format entries such as `0.0.0.0 tracker.example` as `$all` rules, so they take part too. Rules with a path, such as `||host.example/ads.js`, or with other modifiers, such as `$third-party`, `$domain` or `$script`, don't.

The same applies to exceptions: `@@||tracker.example^` unblocks the name, while an exception limited to some context, such as `$third-party`, `$domain` or a path, doesn't. To unblock a host for apps, the user adds a plain exception.

The filter selects rules by their pattern and modifiers, rather than matching the name as a request without a `Referer`. Such a request counts as coming from its own domain, so `@@||host.example^$domain=host.example` would match it and unblock the name by accident.

In the proxy, a rule without `$document` or `$all` doesn't stop a page load the user clicked through to. A lookup doesn't say what it's for, so DNS blocks the name either way. This affects only browsers that bypass the proxy, and hosts excluded from it.

The server doesn't check CNAME chains; the proxy still does. See [Rationale and alternatives](#rationale-and-alternatives).

Hosts excluded from the proxy are filtered too.

#### Blocked names

A blocked name gets `0.0.0.0` for `A`, `::` for `AAAA`, and an empty answer for other types, with Extended DNS Error 17 (Filtered, [RFC 8914](https://www.rfc-editor.org/rfc/rfc8914)). On macOS and Linux, a connection to `0.0.0.0` goes to the local machine, so it fails at once unless a local service listens on that port.

The TTL is 10 seconds. Noticing a broken app, finding the block in the request log and adding an exception takes longer than that, so by the time the user retries, the OS's cache has usually dropped the block. On macOS, mDNSResponder keeps every answer for at least 15 seconds and empty answers for over a minute, whatever their TTL, so an exception can take that long to apply there.

#### Names Zen answers itself

- `localhost` and names under it, with loopback addresses ([RFC 6761](https://www.rfc-editor.org/rfc/rfc6761)).
- `use-application-dns.net`, with NXDOMAIN. This is Firefox's [canary domain](https://support.mozilla.org/en-US/kb/canary-domain-use-application-dnsnet): the answer stops Firefox from turning on its own DoH, which would bypass Zen, in regions where DoH is on by default.
- `resolver.arpa` and names under it, with an empty answer. These names ask the DNS server about itself: mDNSResponder asks for `_dns.resolver.arpa` to discover an encrypted server ([RFC 9462](https://www.rfc-editor.org/rfc/rfc9462)), and Zen offers none.

#### Routing

RFC 0003's resolver sends local names to the OS resolver, but the OS resolver now sends them to Zen, so they would loop. Instead, a plain DNS client queries the network's DNS servers directly. It handles:

- the names RFC 0003 routes to the OS: single-label names, `home.arpa`, `internal`, `lan`, `local`, names under search and match domains, and the user's **Domains that use system DNS**
- reverse lookups for private and link-local addresses, and `ipv4only.arpa`, which only the network can answer
- the lookups RFC 0003 retries through the OS: those whose DoH lookup failed, and those whose DoH answer holds a private address
- every lookup in fallback mode, while a VPN handles all DNS, while the machine has no IPv4 route, and while **Encrypted DNS** is off
- the DoH hostname at bootstrap

So while Zen holds the lease, nothing in Zen calls the OS resolver.

Names under `local` need unicast DNS on networks that run Active Directory under it, such as `corp.local`. Other `.local` names normally resolve over mDNS.

On macOS, single-label names reach Zen with the search domains already appended, so a lookup for `nas` arrives as `nas.lan` and goes to the network's servers.

#### The network's DNS servers

The plain client picks servers by domain, as the OS would without Zen, so a browser's lookup of a name under a VPN's split domain reaches the VPN's servers. Zen reads the servers from the OS, skipping its own entries:

|         | Servers for a domain                                                                                                 | Other names                                                                                                                                      |
| ------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| macOS   | the `dnsinfo` resolver with the longest matching domain, then the lowest order                                       | the primary service's interface-scoped resolver in `dnsinfo`, which holds the servers set by hand, or the ones from DHCP if none are             |
| Windows | NRPT rules other than Zen's, then the adapter whose connection-specific suffix matches, from `GetAdaptersAddresses` | the servers of another program's NRPT rule for `.`, such as Tailscale's, or else those of the default interface                                  |
| Linux   | the link whose search or routing domain matches, from systemd-resolved's `Link` objects over D-Bus                   | the global `DNS=` servers from `resolved.conf` and its drop-ins, other than Zen's, or else those of the default interface's link                 |

The default interface is the one a route lookup picks for a public address. Reading the default route instead would miss VPNs such as OpenVPN, which route all traffic through two `/1` routes.

While a full-tunnel VPN is connected, these are the VPN's servers. Zen still filters lookups and forwards them to these servers, as RFC 0003's resolver does through the OS.

#### Cache

The resolver's cache stores whole responses by name and type, from DoH and from the plain client, with TTLs counted down in the answers it serves. Otherwise its rules follow RFC 0003.

### Network monitor

On macOS and Linux, RFC 0003's network monitor would mistake Zen's own settings for another DNS tool's, and the resolver would stop using DoH. So the monitor ignores them:

- **macOS**: it skips Zen's service ID. It also takes the default servers from the primary service's interface-scoped resolver, as in [The network's DNS servers](#the-networks-dns-servers), not from `State:/Network/Global/DNS`, where configd puts Zen's `127.0.0.1`.
- **Linux**: it skips the global server `127.0.0.1`.
- **Windows**: it skips Zen's NRPT rule. The rule wouldn't turn DoH off, but the monitor would read every TLD in it as a match domain.

The monitor also gains a signal for VPNs that take lookups ahead of Zen: another catch-all entry on macOS, or any link with `~.` on Linux. Its existing flag for a VPN that handles all DNS isn't enough, because it also covers full-tunnel VPNs that Zen keeps filtering under. Settings shows the new signal as a reason. On Linux, Zen also releases the lease while such a VPN is connected; see [VPNs that handle all DNS](#vpns-that-handle-all-dns).

### Helper

The helper does only what needs root or SYSTEM. It is one small program, built for each platform and separate from Zen's binary, so none of Zen's other code runs with full privileges. It has no dependency on Zen's other packages, and takes no addresses or settings from the app: the listening address, the DNS settings and the TLD list are fixed in the helper.

#### Protocol

The app opens one connection to the helper, and the connection is the lease: closing it restores system DNS. Messages are length-prefixed. The app sends one request, `ACQUIRE`, carrying its protocol version. The helper binds the UDP and TCP sockets, listens on the TCP one, passes them to the app, and then points system DNS at them.

The helper then reports the lease's state, with its own version, whenever the state changes: active, or inactive with the reason. The reasons are those in [Settings](#settings) that the helper detects.

The lease matters because a dead DNS server on loopback breaks every lookup. On macOS each uncached lookup hangs for 30 seconds; on Windows and Linux public names fail at once. So when Zen quits, crashes or is killed, the helper restores DNS straight away.

The helper serves one lease at a time.

#### Who may connect

The helper accepts a client running as a user with an active local session, and rejects remote clients. It doesn't check that the client is Zen. Any process running as the user can already make Zen send DNS elsewhere, for example by setting a custom DoH server in Zen's configuration, so a signature check would add little. The boundary is the user.

#### Updates

The helper's TLD list and any security fixes reach users only through a new helper. So Zen updates the helper whenever the installed one is older than its own copy, and never replaces a newer one. The helper accepts a range of protocol versions, so a second user still running an older Zen keeps working after the first user's Zen updates it.

On macOS the helper is part of the app bundle, so updating Zen updates it. On Windows and on Linux tarball installs, each update takes another UAC or pkexec prompt. The helper changes rarely.

### macOS

#### Delivery

The helper is a small binary in the app bundle, registered as a launch daemon with `SMAppService.daemon`. After the approval, launchd starts it whenever Zen connects over a unix socket, with no prompt. The helper's label, path and signing identifier must stay the same across releases, or the registration breaks. Running Zen with `--uninstall-helper` unregisters the helper.

#### Who may connect

The helper reads the client's user ID from the socket's audit token (`LOCAL_PEERTOKEN`) and checks that the user is logged in at the console.

#### Sockets

Only root can bind `127.0.0.1:53`; unprivileged processes can bind port 53 only on the wildcard address. The helper sets `SO_REUSEADDR`, so its bind succeeds even while another process holds port 53 on the wildcard address, and the more specific address then receives the queries. The option also lets it bind again while earlier TCP connections linger in `TIME_WAIT`. The helper passes the sockets to Zen over the unix socket (`SCM_RIGHTS`).

#### DNS settings

The helper writes a temporary value to the dynamic store with `SCDynamicStoreAddTemporaryValue`:

```
State:/Network/Service/<Zen's fixed ID>/DNS
  ServerAddresses          [127.0.0.1]
  SupplementalMatchDomains [""]
  SupplementalMatchOrders  [150000]
```

The empty match domain makes the entry a catch-all. configd drops a temporary value when the process that wrote it exits, so a crashed helper leaves nothing behind.

Among catch-all entries, the lowest order wins. When any catch-all exists, configd gives the primary service's resolver order 200000, so Zen's entry must be lower. At 150000, Zen beats the primary resolver but loses to VPNs that claim every domain, which configd numbers from 100000. Other full-tunnel VPNs become the primary service, so they get 200000 and Zen's entry still wins.

When an entry's order is lowered after mDNSResponder has seen it, mDNSResponder ignores the change until the entry has been removed for a few seconds. So the order is fixed.

#### What still bypasses Zen

- Two-label `.local` names, such as `printer.local`, which mDNSResponder resolves only over mDNS. Longer names under `.local` go to Zen as well.
- VPN split domains, whose longer match wins, and VPNs that claim every domain, whose lower order wins.
- Lookups scoped to an interface, which go to that interface's resolver. Some system daemons make these.

### Windows

#### Delivery

The helper is a SYSTEM service. Zen asks for elevation (`ShellExecuteEx` with `runas`) to install it. The elevated process copies the service binary to `%ProgramFiles%\Zen\`, checks the Authenticode signature of the copy, and creates the service with automatic start and a restart-on-failure policy.

The binary must not live under `%LOCALAPPDATA%`, where Zen itself is installed. The Service Control Manager runs it as SYSTEM, so if the binary were user-writable, any process running as the user could replace it, or plant a DLL next to it, and get SYSTEM on the next start ([T1574.010](https://attack.mitre.org/techniques/T1574/010/)).

Zen's uninstaller runs `Zen.exe --uninstall-helper`, as it runs `--uninstall-ca`. If the service exists, this asks for elevation and removes the service and its rule.

#### Who may connect

The helper listens on a named pipe whose DACL allows SYSTEM, Administrators and interactive users, and rejects remote clients. It checks that the client's session (`GetNamedPipeClientSessionId`) is the active console session.

#### Sockets

The helper binds `127.0.0.1:53` on `ACQUIRE` and passes the sockets to Zen with `WSADuplicateSocketW`.

Internet Connection Sharing binds `0.0.0.0:53`, which doesn't conflict with the helper's bind, in either order. ICS resolves through the DNS Client, so devices sharing the PC's connection get Zen's filtered answers too.

#### DNS settings

The helper adds one Name Resolution Policy Table (NRPT) rule, under `HKLM\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters\DnsPolicyConfig`. It sends names under all of [IANA's top-level domains](https://data.iana.org/TLD/tlds-alpha-by-domain.txt), about 1,435, to `127.0.0.1`. Adding it takes about a second, and the extra lookup latency was too small to measure.

Unlike a single rule for `.`, the TLD list keeps mDNS, LLMNR and NetBIOS name resolution working: names under non-public TLDs match no rule.

The most specific namespace wins, whatever order the rules were added in. So while Zen's rule is in place, another program's rule for `.`, such as Tailscale's when it overrides local DNS, gets only names under non-public TLDs. Zen forwards the rest to that rule's servers.

The rule is persistent. The helper removes it on release, and whenever the service starts, in case the service died holding a lease. While the rule is in place but nothing answers, public names fail within 15 ms and local names keep working.

#### Group Policy

When Group Policy sets any NRPT rules, Windows silently ignores local ones, though `Get-DnsClientNrptRule` still lists them. The helper checks the policy key and reports the conflict instead of adding the rule.

#### What still bypasses Zen

- single-label names and names under non-public TLDs, such as `nas.lan` or `printer.local`, which match no namespace in Zen's rule
- names under TLDs added after the installed helper's release
- VPN NRPT rules for specific namespaces, such as `.corp.example`, which win over Zen's
- tools with their own DNS client that ignore NRPT, such as `nslookup` and apps built on c-ares

### Linux

#### Delivery

The helper is a root service started by systemd socket activation: `zen-dns-helper.socket` listens on `/run/zen/helper.sock`. Tarball installs place the binary in `/usr/local/libexec/zen` and the units in `/etc/systemd/system`, with one pkexec prompt. The AUR package ships them in `/usr/lib`, and enabling the socket takes the same prompt. `zen --uninstall-helper` removes the helper, and `install.sh` runs it when uninstalling Zen.

#### Who may connect

The helper reads the client's user ID with `SO_PEERCRED` and asks systemd-logind whether that user has an active local session.

#### Sockets

The helper binds `127.0.0.1:53` and passes the sockets with `SCM_RIGHTS`.

#### DNS settings

The helper writes `/run/systemd/resolved.conf.d/zen.conf` and restarts systemd-resolved:

```ini
[Resolve]
DNS=
DNS=127.0.0.1
Domains=~.
DNSSEC=no
DNSOverTLS=no
```

The empty `DNS=` line clears the global servers set in `resolved.conf` and earlier drop-ins. Without it, Zen's server would come after theirs, and they would get every lookup.

The routing domain `~.` sends every name without a more specific route to Zen, ahead of links that are only the default route.

Applying and removing the file both need a restart. `reload` is new in systemd 256, and even there it leaves the `~.` route in place after the file is removed. `ExecStopPost=` in the unit removes the file and restarts systemd-resolved if the helper dies holding a lease. `/run` is cleared at boot.

Drop-ins are read in filename order across `/etc`, `/run` and `/usr/lib`, so one that sorts after `zen.conf` can still add a global server. systemd-resolved switches to that server after a single failed query to Zen, and stays there. So after each restart, the helper checks over D-Bus that `127.0.0.1` is the only global server, and reports the conflict otherwise.

`DNSSEC=no` and `DNSOverTLS=no` override the user's settings while Zen is active:

- With `DNSOverTLS=yes`, systemd-resolved tries TLS to Zen and lookups hang for two minutes. Zen's upstream queries are encrypted only when a DoH server is selected.
- `DNSSEC=no` turns off validation, because Zen's block answers can't be signed.

Zen requires stub mode because many programs read `/etc/resolv.conf` themselves: glibc without `nss-resolve`, as on Ubuntu, and Chrome's built-in DNS client, which queries `127.0.0.53` only when it's the sole name server listed. In the other modes, these programs would query the network's servers directly.

#### VPNs that handle all DNS

A VPN link with its own `~.` route ranks equally with Zen's global one. systemd-resolved sends every lookup to both and takes the first successful answer, so a block holds only if Zen answers first, and an empty or NXDOMAIN answer never beats an address. So while another link has `~.`, Zen releases the lease, and Settings says why. Zen takes the lease again when the link goes.

#### What still bypasses Zen

- names under any link's search or routing domain, such as a VPN's split domains or a router's `fritz.box`, which go to that link's servers only
- LLMNR and mDNS, handled by systemd-resolved or Avahi
- containers on Docker's default bridge network, which get the upstream servers because `resolv.conf` can't carry a loopback address into a container

### Several users

System DNS is shared by every user and system service, and Zen can't tell whose lookup it is: queries arrive from the OS resolver, not the app. If user A's Zen held the lease while user B was logged in, B's lookups would follow A's rules and appear in A's request log.

So while more than one user is logged in, the helper restores system DNS and reports the lease as inactive, and each copy of Zen runs proxy-only. Logged-in users include those left logged in by fast user switching and, on Windows, Remote Desktop sessions.

### Browsers

Chrome, Edge and Firefox resolve through Zen on all three platforms, without changes:

|         | Chrome and Edge                                                                                                                             | Firefox                                 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| macOS   | Zen's catch-all entry makes Chrome's built-in DNS client treat the configuration as unhandled, so Chrome falls back to the system resolver. | uses the system resolver                |
| Windows | any NRPT rule turns the built-in DNS client off                                                                                             | any NRPT rule turns its default DoH off |
| Linux   | the built-in client queries `127.0.0.53`, which forwards to Zen                                                                             | uses the system resolver                |

Chrome's automatic DoH upgrade doesn't apply either. DoH that the user turns on in the browser still bypasses Zen.

### Scenarios revisited

- A game's telemetry host and a desktop app's ad server are blocked, though neither uses the proxy.
- On café Wi-Fi with a DoH server selected, the network no longer sees apps' lookups of public names.

## Drawbacks

- A privileged component, with its own install, update and removal on each platform, and an administrator's approval to install and, on Windows and Linux tarball installs, to update.
- DNS blocking can't use rules that need a page, path, resource type or third-party context.
- Lookups arrive from the OS resolver, so Zen can't attribute them to an app, and per-app routing doesn't apply to DNS filtering.
- Some lookups bypass Zen on each platform. See the per-platform lists.
- Some VPNs turn DNS filtering off while they're connected: on macOS, those that claim every domain; on Linux, those with their own `~.` route.
- With **Encrypted DNS** off, Zen forwards lookups in plaintext, even where the OS encrypted them before: DoH on Windows 11, DNS over TLS in systemd-resolved, and mDNSResponder's upgrade to an encrypted server that the network offers.
- On Linux, Zen turns off systemd-resolved's DNSSEC validation while active.
- On a shared machine, DNS filtering is off while more than one user is logged in.

## Rationale and alternatives

**Capturing DNS traffic instead of changing DNS settings.** A TUN device needs a userspace network stack, far more code than DNS needs. A Windows WFP driver needs an EV certificate and Microsoft's attestation signing, and a bug in it can crash the machine. WinDivert is flagged by anti-cheat software.

**Setting each adapter's DNS servers.** It competes with DHCP and VPN clients, and overwrites servers the user set by hand, which Zen would have to restore exactly. On macOS it also persists after a crash, unlike the temporary value Zen writes.

**A macOS DNS proxy extension (`NEDNSProxyProvider`).** It needs a system extension, a separate entitlement and a different packaging model. It's worth revisiting if Zen moves to Network Extensions for other reasons.

**Yielding to full-tunnel VPNs on macOS.** It would turn filtering off while the VPN is connected, and some VPNs are hard to detect: Tunnelblick writes its servers into the physical service. Forwarding to the VPN's servers keeps both its DNS and filtering.

**Running all of Zen as root or SYSTEM.** It would remove the helper, but the proxy, filter-list parsing and UI would run with full privileges. The same applies, on Windows, to running `Zen.exe` in a service mode instead of a separate helper.

**Checking CNAME chains in the DNS server.** Sites use CNAMEs mainly to make trackers look first-party to browsers, and the proxy already checks browsers' requests. It skips page loads, because a site's own host can be a CNAME for a listed host, such as a blog on a hosting platform. The DNS server can't tell a page load from any other lookup, so it would block such sites outright.

**Applying rules and exceptions limited to some context.** DNS can't see the context, so it would have to guess. Treating every lookup as third-party would apply thousands of EasyPrivacy rules, such as the one for `google-analytics.com`, but block sites' and apps' own hosts. Letting every exception win would unblock 122 domains in EasyList and EasyPrivacy, including `adnxs.com`, because of fixes mostly meant for single sites. Browsers still get both through the proxy.

**NXDOMAIN for blocked names.** It fails as quickly, but some stub resolvers then retry the name with the search domains appended, sending it to the network's DNS. AdGuard Home and Pi-hole answer `0.0.0.0` by default.

**Not doing this.** Apps outside the proxy stay unfiltered, and their lookups stay in plaintext.

## Prior art

- **[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)** and **[Pi-hole](https://pi-hole.net)**: network-wide DNS blockers. AdGuard Home applies the subset of adblock syntax that fits DNS, as this RFC does, and checks CNAME chains.
- **[NextDNS CLI](https://github.com/nextdns/nextdns)**: runs a local DNS proxy as a system service and points the system's DNS at it, restoring the settings on deactivation.
- **[Tailscale](https://github.com/tailscale/tailscale/tree/main/net/dns)**: configures split DNS through NRPT on Windows and systemd-resolved on Linux.

## Security & privacy considerations

**The helper's attack surface.** The helper runs as root or SYSTEM and accepts local connections from users with an active local session. It handles one request, and takes no addresses or settings from the client.

**What a misused helper gives away.** A process that gets the lease answers DNS for every user and system service on the machine. Any process running as the logged-in user can get it. Standard users can't normally change system DNS on macOS or Windows, so installing the helper gives them that ability. The administrator approves this at install.

**Port squatting.** The helper points system DNS at Zen's address only after binding it itself, so another process can't receive the system's lookups. On macOS and Linux, binding `127.0.0.1:53` needs root, and on macOS a user's socket on the wildcard address doesn't stop the helper's bind. On Windows, any process can bind port 53 while Zen is off, and so keep DNS filtering off; Settings then says another program is using port 53.

**Failure.** A dead DNS server on loopback breaks every lookup. So the lease ends when Zen exits for any reason, and each platform cleans up its DNS settings after a helper crash. A hung Zen keeps the lease, so every lookup fails until the user quits it. This is accepted rather than handled with a heartbeat: a hung Zen already breaks browsing through the proxy.

**Silent loss of protection.** Lookups can stop reaching Zen without any error. The checks listed in [Settings](#settings) catch the known causes. Others go unnoticed until a status probe is added. See [Future possibilities](#future-possibilities).

**Who sees lookups.** With a DoH server selected, the provider sees every app's lookups except those listed in [Routing](#routing), which go to the network's DNS in plaintext, as in RFC 0003. Zen never writes lookups to disk. The request log shows blocked names, so the several-users rule keeps one user's lookups out of another's log.

**Answers from a hostile network.** With a DoH server selected, the network can answer only the lookups listed in [Routing](#routing). That includes every lookup in fallback mode, which a network can force by blocking DoH, as in RFC 0003. With **Encrypted DNS** off, it can answer every name, as it could before Zen.

## Unresolved questions

To resolve during implementation:

- **macOS approval edge cases**: whether `SMAppService` registration works outside `/Applications`, whether approval survives an update that changes the helper binary, what stays behind when the user deletes the app without removing the helper, and what unsigned development builds use instead.
- **Detecting another logged-in user** reliably on each platform, including fast user switching and Remote Desktop.
- **On real hardware**: sleep and wake, captive portals, common VPN clients, and whether iCloud Private Relay sends lookups around Zen.

Out of scope:

- DoH configured in browsers
- QUIC and other non-DNS traffic outside the proxy

## Future possibilities

- A status probe. The OS's settings don't prove that lookups reach Zen. After applying the settings and on each network change, Zen would ask the OS resolver for a random name and check that its own server received the query. Avoiding false alarms right after a network change and while offline needs tuning on each OS.
- On macOS 26, standard users get an administrator prompt each time Zen sets or clears the PAC URL. The helper could take that over, removing the prompt.
- A machine-wide mode for shared machines, with one configuration set by an administrator.
- Serving DNS to other devices on the network, as Pi-hole does.
