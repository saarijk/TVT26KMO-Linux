# Week 7: AppArmor, nftables and vulnerability research

Week 7 has four independent tasks:

| Task | Topic | Evidence |
|---|---|---|
| A | Node.js TCP logger confined with AppArmor and `chattr +a` | [apparmor/](apparmor/) |
| B | Software firewall with nftables | [nftables/](nftables/) |
| C | Two actively exploited vulnerabilities from the CISA KEV catalog | [cisa/tehtava-c.txt](cisa/tehtava-c.txt) |
| D | One Node.js and one Nginx CVE with CVSS above 8 | [cisa/tehtava-d.txt](cisa/tehtava-d.txt) |

The same screenshots are also on the web server of server A:

- http://195.148.31.130/viikko7/apparmor/
- http://195.148.31.130/viikko7/nftables/
- http://195.148.31.130/viikko7/cisa/tehtava-c.txt
- http://195.148.31.130/viikko7/cisa/tehtava-d.txt

## Environment

| | Server A | Server B |
|---|---|---|
| Role | machine under test (AppArmor and firewall) | test machine (scans, curl, tcpdump) |
| Public IP | 195.148.31.130 | 86.50.23.104 |
| OS | Ubuntu 22.04 | Ubuntu 22.04 |

The tutorials were written for Ubuntu 26.04. My servers run 22.04, which caused a few differences (see "Problems and fixes"). Before starting, I took a snapshot of server A (`serverA-before-week7`).

---

## Task A: AppArmor

### What was built

A small Node.js TCP server listens on `127.0.0.1:31234` and appends every received line to `/var/lib/tcp-logger/received.log`. It runs as a dedicated system user (`tcplogger`) that cannot log in. Two independent protections limit what the service can do:

1. **AppArmor profile `tcp-logger`.** An allow-list: the only ordinary file it can write is `received.log` (`w`, no `r`). It cannot start other programs or create files elsewhere.
2. **Append-only file attribute (`chattr +a`).** The file system itself only allows adding data to the end of the log. Even a process that is allowed to write cannot truncate or rewrite it.

Together this is "defence in depth": if the application is compromised, the damage it can do is limited from the outside.

### Steps

1. **Install and check.** `sudo apt install nodejs apparmor apparmor-utils netcat-openbsd`. Node is v12.22.9, AppArmor parser 3.0.4, `/sys/module/apparmor/parameters/enabled` shows `Y`.
2. **User and folders.** System user `tcplogger` (`--shell /usr/sbin/nologin`). `/opt/tcp-logger` and `/var/lib/tcp-logger` are owned by root, so the service cannot replace its own code. Only `received.log` belongs to `tcplogger`.
3. **Application.** `/opt/tcp-logger/server.js`. It opens the log with `O_WRONLY | O_APPEND` and no `O_CREAT`.
4. **Test without a profile** (section 4): the server works with only normal Linux permissions. See `apparmor-04-test-without-profile.png`.
5. **Append-only flag.** `sudo chattr +a /var/lib/tcp-logger/received.log`, checked with `lsattr` (an `a` appears in `-----a--------e-------`).
6. **Profile** (`/etc/apparmor.d/tcp-logger`), loaded with `sudo apparmor_parser -r`. Checked with `grep tcp-logger /sys/kernel/security/apparmor/profiles`, which shows `tcp-logger (enforce)`.
7. **Run confined:**
   ```bash
   sudo -u tcplogger aa-exec -p tcp-logger -- /usr/bin/node /opt/tcp-logger/server.js
   ```
   `ps -eo pid,user,label,args` shows the label `tcp-logger (enforce)`. See `apparmor-06-enforced.png`.
8. **systemd service** (`/etc/systemd/system/tcp-logger.service`) with `AppArmorProfile=tcp-logger`, `NoNewPrivileges=true`, `CapabilityBoundingSet=` and `Restart=on-failure`. `cat /proc/$PID/attr/current` shows `tcp-logger (enforce)`.

The key rule in the profile:

```
/var/lib/tcp-logger/received.log w,
```

### Test results (section 7)

Each test starts a **new** Node process inside the same profile, to imitate an attacker who can run code inside the service.

| Test | Result | Who blocked it |
|---|---|---|
| A: append a line to the log | works | allowed on purpose |
| B: read the log | `EACCES` | AppArmor (the profile gives `w` but not `r`) |
| C: open for writing without `O_APPEND` | `EPERM` | the file system's `a` attribute (also fails without any profile) |
| D: create a file in `/tmp` | `EACCES` | AppArmor |
| E: read `/etc/passwd` | `EACCES` | AppArmor |
| F: start `/usr/bin/id` | `EACCES` | AppArmor |

Screenshots: `apparmor-07a` to `apparmor-07f`.

### The AppArmor log (section 8)

`sudo journalctl -k -b | grep 'apparmor="DENIED"' | grep 'profile="tcp-logger"'` shows the blocked operations: `open` of `/etc/passwd` (mask `r`), `mknod` of `/tmp/tcp-logger-test.txt` (mask `c`) and `exec` of `/usr/bin/id` (mask `x`). It also shows repeated denials of reads of `/usr/share/zoneinfo-icu/...`, which are time-zone data files that Node on this system tries to read. The profile from the tutorial does not list that path. Node carries on without it and the service works, so I left the profile as the tutorial gave it. The cleaner fix would be a narrow `r` rule for that path. See `apparmor-08-denied-log.png`.

### systemd (section 9)

The service is `active (running)`, the process is confined (`tcp-logger (enforce)`), messages are logged, and the `a` attribute is still set. A restart and a full reboot of the server both left it confined and working. Screenshots: `apparmor-09a`, `09b`, `09c`.

### Problems and fixes

- **Old Node.js.** Ubuntu 22.04 installs Node 12. The tutorial uses `require('node:net')`, which Node 12 does not understand. I changed `'node:net'` to `'net'` and `'node:fs'` to `'fs'` (`sed -i "s/'node:/'/g"`). The test commands in section 7 got the same change.
- **Typos I made while typing the code:** `socet` instead of `socket`, `line 0 '\n'` instead of `line + '\n'`, a single quote instead of a backtick in a template string, and `/otp/` instead of `/opt/` in the profile (the profile still loaded, but the program could not have read its own file). Syntax checks (`node --check`, `apparmor_parser -Q`) and `grep` on the lines made them easy to find.
- **Test C used a misspelled constant** (`OWRONLY`). Node then opened the file read-only, and the profile blocked that read with `EACCES`, which looked like an AppArmor result. With `O_WRONLY` spelled correctly the result is `EPERM`, from the file system. Lesson: check what a test actually did before trusting the result.

### Limits of this protection

- `network inet stream` allows any TCP socket, not only port 31234, and does not stop outgoing connections.
- AppArmor works by path. It does not stop a flaw inside the allowed behaviour itself (for example, a program that is allowed to append can append junk).
- The `a` attribute only stops rewriting. The file can still grow without limit, so log rotation and disk limits would be needed in real use. Rotation needs a way to remove the attribute, which the service itself cannot do.

---

## Task B: nftables

### How the setup works

There are two firewalls in series. The **cPouta security group** (outside the VM) decides what reaches the VM, and **nftables** (inside) decides what the VM accepts. For the exercise I opened 443, 8080, 9090 and ICMP in the cloud group, so that nftables could do the real filtering. Server B was used as the tester (`nmap`, `curl`, `tcpdump`).

Safety measures:

- A timer (`systemd-run --on-active=10min nft flush ruleset`) that clears the firewall if I locked myself out, cancelled only after a new SSH login worked.
- The original SSH session stayed open, and every change was tested with a new connection.
- The rules were not saved until SSH was confirmed.

### Steps and results

| Step | What I did | Screenshot |
|---|---|---|
| Baseline | Port scan before any firewall: 22, 80, 8080 `open`, 443 and 9090 `closed` | `nft-03-scan-with-firewall.png` (top part) |
| First firewall | Default-drop input policy, SSH, loopback, ICMP, DHCP, established/related | `nft-02-ruleset-active.png` |
| Scan with firewall | 22 `open`, 80, 443, 8080 and 9090 `filtered` | `nft-03-scan-with-firewall.png` (bottom part) |
| Add/remove a rule | `insert rule ... tcp dport 80`, listed with `-a`, deleted by handle | `nft-05-http-allowed-then-blocked.png` |
| Rule order | A rule added with `add` goes to the end, after the final `drop`, so it never matches | (no screenshot) |
| Source address | 8080 allowed only from B | `nft-06-8080-allowed-from-b.png` |
| Wrong address | Rule for `192.0.2.123`: B is blocked | `nft-06-8080-wrong-address.png` |
| DROP versus REJECT | DROP: curl waits 5 s. REJECT: `Connection refused` at once | `nft-07-drop-delay.png`, `nft-08-reject-tcp-reset.png` |
| Connection tracking | `conntrack -L` | `nft-09-conntrack-list.png` |
| State rule experiment | Deleted `ct state established,related` while A was the client: the reply from B was dropped | `nft-10a`, `10b`, `10c` |
| Counters | Counters before and after a ping, SSH check and port scan | `nft-11a`, `nft-11b` |
| Final tests | The full policy tested from B | `nft-12-final-tests.png` |
| Logging | Rate-limited `NFT-DROP:` log lines | `nft-13.png` |
| Persistence | `systemctl enable --now nftables`, then a reboot | `nft-14`, `nft-15` |

### Things I learned

- **Order matters.** Rules run top to bottom and the first match wins. A rule placed after the final `drop` is never reached.
- **DROP versus REJECT.** DROP sends nothing back, so the client waits and `nmap` says `filtered`. REJECT with `tcp reset` answers at once with a TCP RST (`Flags [R.]` in tcpdump), so the client says `Connection refused` and `nmap` says `closed`.
- **Why the state rule exists.** Without `ct state established,related`, replies to connections that A itself starts (for example A downloading from B) are dropped. The outgoing request is allowed by the output chain, but the reply is a new unknown packet on the input chain. SSH kept working only because of its own `tcp dport 22` rule.
- **Counters show which rule matched.** The ICMP rule counted only 1 packet for 4 pings, because the later pings were already classified as `established` by the earlier state rule.
- **The log shows real traffic.** During the exercise, the log recorded an unknown outside host probing port 8080. Public addresses are scanned constantly, so a default-deny policy matters.

### Final configuration (`/etc/nftables.conf`)

```
#!/usr/sbin/nft -f

flush ruleset

table inet firewall {
    chain input {
        type filter hook input priority 0; policy drop;

        iifname "lo" counter accept
        tcp dport 22 counter accept
        tcp dport 80 counter accept
        tcp dport 443 counter accept
        ip saddr 86.50.23.104 tcp dport 8080 counter accept
        ip saddr 86.50.23.104 tcp dport 3306 counter accept

        ct state established,related counter accept
        ct state invalid counter drop

        ip protocol icmp counter accept
        meta l4proto ipv6-icmp counter accept

        meta nfproto ipv4 udp sport 67 udp dport 68 counter accept
        meta nfproto ipv6 udp sport 547 udp dport 546 counter accept

        limit rate 5/second burst 10 packets log prefix "NFT-DROP: "
        counter drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

This implements the required policy. SSH, HTTP and HTTPS are open to everyone over IPv4 and IPv6 (the `inet` table covers both). Port 8080 is open only to server B over IPv4. ICMP, loopback and established traffic are allowed, and invalid packets are dropped (the SSH rule sits before that). Other incoming traffic is logged at a limited rate and dropped, forwarding is blocked, and outgoing traffic is allowed. The rule for port 3306 is **my own addition**, not part of the tutorial's table: server B replicates a MariaDB database from A (from earlier weeks), and the final `drop` would cut that connection.

After enabling the `nftables` service and rebooting, the rules were active again and SSH worked.

### Problems and fixes

- **Replication.** I added the 3306 rule from B to the very first config, so the firewall never interrupted the database replication. The counter on that rule showed the replication traffic passing.
- **Stacked rules.** In the source-address test, an earlier rule for B was still in the chain, so the wrong-address test seemed to fail. The fix is the tutorial's own pattern: reload the base config (`nft -f`), add one rule, then test.
- **Reload versus delete.** Reloading the config removes temporary rules as well, which is quicker than deleting by handle. Deleting by handle is the precise tool, and I used it in the HTTP step.

---

## Task C: actively exploited vulnerabilities (CISA KEV)

Details in [cisa/tehtava-c.txt](cisa/tehtava-c.txt):

1. **Linux kernel BPF reuseport use-after-free, CVE-2026-52910.** A race condition and memory corruption in the kernel. A local user can gain higher privileges, possibly root. Published 19 June 2026 together with the fix, added to the KEV catalog on 9 December 2026, and a public exploit is referenced.
2. **GeoServer WFS XML injection, CVE-2026-120705.** An unauthenticated attacker can read local files or make the server fetch URLs, and chained with other GeoServer flaws this leads to remote code execution. Published in late November 2026, added to the KEV catalog on 27 November 2026, fixed in 2.27.7, 2.28.6 and 3.0.2.

## Task D: CVEs from CVE Details

Details in [cisa/tehtava-d.txt](cisa/tehtava-d.txt):

1. **Node.js (undici), CVE-2026-109829.** CVSS 9.1, published 15 October 2026. Cache poisoning when redirect handling and a shared cache are used together. Fixed in undici 7.30.1 and 8.12.2.
2. **Nginx, CVE-2026-123633.** CVSS 9.2, published 18 November 2026. A use-after-free in the HTTP/2 proxying path that can crash a worker, or run code if ASLR is off or bypassed.

---

## Final state and cleanup

- The nftables firewall stays active and allows HTTP and HTTPS, so the peer reviewers can reach the pages.
- The security group rules for 8080, 9090 (server A) and 8000 (server B), opened only for the exercise, were removed again.
- The `tcp-logger` service was stopped and disabled after the exercise, as the tutorial asks.
- No keys or passwords were added to this repository.
