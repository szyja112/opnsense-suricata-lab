# OPNsense + Suricata lab: segmentation, IDS/IPS and SIEM logging

A home lab project. I built a small segmented network with my own firewall, added an intrusion detection and prevention system, attacked it from a separate "attacker" zone, and sent all firewall and IDS events to a SIEM.

The goal was not just to install tools. The goal was to **prove** each piece works with a repeatable test and evidence.

> **About the screenshots:** lab addresses are replaced with role names: `attacker`, `target`, `siem`, `firewall`, `hypervisor`, `home-router` and the zones `LAB_LAN`, `ATTACK_NET`, `WAN`. MAC addresses, SSH host keys and serial numbers are covered with `masked` boxes. The OPNsense interface is in Polish.

---

## Results at a glance

| Requirement | Status | Evidence |
|---|---|---|
| (a) Two zones with default deny and documented exceptions | ✅ | [Stage 2](#stage-2-firewall-rules-default-deny) |
| (b) Suricata with ET Open rules, first IDS, then IPS | ✅ | [Stage 3](#stage-3-suricata-in-ids-mode), [Stage 4](#stage-4-suricata-in-ips-mode) |
| (c) An attack triggers an alert, and IPS blocks it | ✅ | [Stage 3](#stage-3-suricata-in-ids-mode), [Stage 4](#stage-4-suricata-in-ips-mode) |
| (d) Firewall and Suricata logs reach the SIEM | ✅ | [Stage 5](#stage-5-logs-to-the-siem) |
| (e) Rule table with reasons and a network diagram | ✅ | [Architecture](#architecture), [Stage 2](#stage-2-firewall-rules-default-deny) |

---

## Architecture

```text
                         Internet
                            |
                 [WAN]      |
+---------------------------+----------------------------------+
| Proxmox host (one mini PC)                                   |
|                                                              |
|              +-------------------------------+               |
|              |           firewall            |               |
|              |     OPNsense + Suricata IPS   |               |
|              |       + Wazuh agent           |               |
|              +-------+---------------+-------+               |
|                      |               |                       |
|        [LAN]         |               |       [ATTACK]        |
|  +-------------------+-----+   +-----+--------------------+  |
|  | LAB_LAN  (protected)    |   | ATTACK_NET  (untrusted)  |  |
|  |                         |   |                          |  |
|  |  siem    Wazuh          |   |  attacker                |  |
|  |  target  Ubuntu + agent |   |  Debian container        |  |
|  |                         |   |  nmap, hydra, curl       |  |
|  +-------------------------+   +--------------------------+  |
|                                                              |
|  firewall --(agent: firewall + Suricata logs)--> siem        |
+--------------------------------------------------------------+
```

| Zone | Bridge | Who is there | Trust |
|---|---|---|---|
| WAN | vmbr1 | firewall WAN side (NAT on the host) | internet side |
| LAB_LAN | vmbr2 | siem, target | protected |
| ATTACK_NET | vmbr3 (no host address) | attacker | untrusted, default deny |

- **One mini PC** (4 cores, 16 GB RAM) running Proxmox VE.
- **firewall:** OPNsense VM with three network cards: WAN, LAB_LAN and ATTACK_NET.
- **siem:** Wazuh all-in-one (manager, indexer, dashboard).
- **target:** Ubuntu VM with a Wazuh agent. This is the machine I attack.
- **attacker:** small Debian container with `nmap`, `hydra` and `curl`.
- Each zone is a **separate virtual bridge**. The attacker bridge has no address on the host, so the only way out of ATTACK_NET is through the firewall. Every packet from the attacker is seen by the firewall rules and by Suricata.
- The lab is fully virtual. It is **not** connected to my home network as a gateway.

---

## Stages

### Stage 1: Attacker zone

**What I did**
- Created a new bridge for ATTACK_NET with no host address.
- Added a third virtual NIC to OPNsense and assigned it as the `ATTACK` interface.
- Created the attacker container with a static address. Gateway and DNS point to the firewall.
- Gave OPNsense 3 GB of RAM, because Suricata needs more memory.

**Why this way**
- **A container instead of a Kali VM.** RAM is tight on one mini PC (the SIEM alone needs 8 GB). A container uses about 0.5 GB, and command-line tools are enough for the tests.
- **A separate bridge.** If the attacker and the target were on the same bridge, their traffic would never pass through the firewall.

![Proxmox bridges](img/d1-proxmox-bridges.png)

*Proxmox network: `vmbr3` is the new ATTACK_NET bridge. It has no address on the host.*

![OPNsense interface assignments](img/d1-opnsense-interface-assignments.png)

*OPNsense now has three interfaces: WAN, LAN and the new ATTACK (`opt1` on `vtnet2`).*

![OPNsense interfaces overview](img/d1-opnsense-interfaces-overview.png)

*All three interfaces are up. Only WAN has a default gateway. ATTACK has its own route to ATTACK_NET.*

![Attacker pings the gateway](img/d1-attacker-ping-gateway.png)

*From the attacker container: the firewall answers on the ATTACK interface.*

![Attacker reaches the internet](img/d1-attacker-ping-internet.png)

*DNS and internet work through the firewall (still with a temporary allow-all rule at this point).*

![Attacker HTTPS check](img/d1-attacker-https-check.png)

*HTTPS to a package mirror works, so the container can install tools.*

![Host RAM](img/d1-host-ram.png)

*Host memory after adding the attacker: about 6 GB still available.*

---

### Stage 2: Firewall rules (default deny)

**What I did**
- Created aliases, so rules read like sentences and do not contain raw addresses: `LAB_LAN`, `ATTACK_NET`, `CEL_TESTOW` (the test target), `RFC1918` (all private networks), `PORTY_CELU` (target ports 22, 8080), `PORTY_WWW` (web ports 80, 443). Alias names are in Polish, as in my config.
- **LAN:** block `LAB_LAN → ATTACK_NET` on top, above the default "allow LAN" rule.
- **ATTACK:** only four exceptions, then an explicit block:

| # | Action | From | To | Port | Log | Reason |
|---|---|---|---|---|---|---|
| 1 | Pass | ATTACK_NET | firewall | 53 | no | DNS only through the firewall |
| 2 | Pass (ICMP) | ATTACK_NET | firewall | – | no | Ping the gateway for troubleshooting |
| 3 | Pass | ATTACK_NET | CEL_TESTOW | PORTY_CELU | yes | The test target. Nothing else in LAB_LAN is reachable |
| 4 | Pass | ATTACK_NET | **not** RFC1918 | PORTY_WWW | no | Internet for updates. Private networks (home network, host) stay blocked |
| 5 | Block | ATTACK_NET | any | – | yes | Default deny, explicit so it is visible in logs |

- Removed the temporary allow-all rule from Stage 1.

![Firewall aliases](img/d2-firewall-aliases.png)

*The aliases used by the rules. `RFC1918` lists all private ranges.*

![Firewall rules](img/d2-firewall-rules.png)

*Final rules: the LAN block on top, then the five ATTACK rules in order. First match wins.*

**How I tested it**
- From the attacker: ping to the internet, the home router, the SIEM dashboard and other ports on the target are blocked. SSH and port 8080 on the target are allowed.
- From LAN: ping to the attacker is blocked.

![Live view of the tests](img/d2-live-view-tests.png)

*Firewall live log. Red: blocked by "Domyślny zakaz (jawny)" (explicit default deny) and by the LAN block. Green: allowed by "Ataki testowe na endpoint" (test target rule).*

**What I learned**
- **Timeout vs "Connection refused".** A timeout means the firewall dropped the packet. "Connection refused" means the packet reached the host, but nothing listens on that port. This is a simple way to prove a rule works.
- **One connection, two log lines.** Each allowed connection shows twice in the live log: once when it enters the ATTACK interface (my rule decides) and once when it leaves on LAN (the firewall's built-in outbound rule).

---

### Stage 3: Suricata in IDS mode

**What I did**
- Turned off hardware offloading (CRC, TSO, LRO, VLAN filtering). Suricata must see packets as they are on the wire.
- Enabled Suricata **only on the ATTACK interface**: less noise, less RAM.
- Set **Home networks to `LAB_LAN` only** (see problems below).
- Enabled ET Open categories: `scan`, `attack_response`, `exploit`, `policy`, `web_server`.

![Suricata IDS settings](img/d3-suricata-settings-ids.png)

*Suricata: PCAP live mode (IDS), ATTACK interface only, Home networks set to LAB_LAN.*

**How I tested it**
- On the target I served a file with the text `uid=0(root) gid=0(root) groups=0(root)`. This looks like the output of `id` on a hacked server. Then I fetched it from the attacker.
- Ran `nmap -Pn -sV -sC -O -p 22,8080` against the target.

![Attacker IDS tests](img/d3-attacker-ids-tests.png)

*Both tests from the attacker. Nmap warns that OS detection is unreliable: the firewall hides every port except the two exceptions.*

**Result: 39 alerts, 5 signatures**

| SID | Signature | How it detects |
|---|---|---|
| 2009358 | ET SCAN Nmap Scripting Engine User-Agent | Content: the HTTP User-Agent says "Nmap Scripting Engine" |
| 2018489 | ET SCAN NMAP OS Detection Probe | Packet shape of OS detection probes |
| 2001219 | ET SCAN Potential SSH Scan | Rate: many SSH connections in a short time |
| 2100498 | GPL ATTACK_RESPONSE id check returned root | The **server's response** contains `uid=0(root)` |
| 2019284 | ET ATTACK_RESPONSE Output of id command from HTTP server | Same event, a more specific rule |

![IDS alerts](img/d3-ids-alerts.png)

*All alerts have the action `allowed`: IDS mode only watches. The last two rows go from the target to the attacker.*

![IDS alert details](img/d3-ids-alert-details.png)

*One alert in detail: the Nmap Scripting Engine User-Agent is visible in the HTTP data.*

The two ATTACK_RESPONSE alerts go **from the target to the attacker**. They fire on the reply, not on the request. In a SOC this is a strong sign that an attack may have worked.

![Host RAM with Suricata](img/d3-host-ram-with-suricata.png)

*Suricata with rules loaded uses about 3 GB of host RAM. Still no swap.*

---

### Stage 4: Suricata in IPS mode

**What I did**
- Created a policy: rules from `scan` and `attack_response` change from **Alert** to **Drop**. Other categories only alert.
- Switched the capture mode from PCAP (IDS) to **Netmap (IPS)**.

**Why only two categories?** I block only what I tested and trust. Other categories stay in alert mode first, so I can watch for false positives before they block normal traffic.

![IPS drop policy](img/d4-ips-drop-policy.png)

*The policy: `emerging-attack_response` and `emerging-scan`, action Alert → "Odrzuć" (Drop).*

![Suricata IPS settings](img/d4-suricata-settings-ips.png)

*Capture mode changed to Netmap (IPS). Everything else stays the same.*

**How I tested it**
The web server log on the target was the main evidence. It shows which requests really arrived.

| Test | Attacker sees | Target web log | Meaning |
|---|---|---|---|
| Normal `GET /` | page loads | `GET / 200` | Normal traffic still works |
| Request with Nmap User-Agent | timeout | **nothing** | Blocked **on the way to** the target |
| `GET /id.txt` | **empty** | `GET /id.txt 200` | The server answered, but the reply was blocked **on the way back** |
| `nmap -Pn -sV -sC` | no HTTP script results, 126 s instead of 15 s | service probes only | NSE requests dropped, nmap waited for timeouts |

![Attacker IPS tests](img/d4-attacker-ips-tests.png)

*From the attacker: the normal request works, the Nmap User-Agent request times out, `id.txt` returns nothing, and nmap gets no HTTP script output.*

![Target web log 1](img/d4-target-web-log-1.png)

*Target web server log. `GET /` and `GET /id.txt` arrived (status 200). The Nmap User-Agent request between them never arrived.*

![Target web log 2](img/d4-target-web-log-2.png)

*The rest of the log: nmap `-sV` service probes (raw TLS bytes, code 400) still reached the server, because they match no signature in the drop policy.*

![IPS alerts blocked](img/d4-ips-alerts-blocked.png)

*Same kinds of alerts as in Stage 3, now with the action `blocked`.*

![IDS vs IPS: the same alerts](img/d4-ids-vs-ips-attack-response.png)

*The same two ATTACK_RESPONSE signatures for the same test: `allowed` in IDS mode (bottom rows, Stage 3) and `blocked` in IPS mode (top rows, Stage 4).*

- The **same alerts** (2100498, 2019284) show `allowed` in IDS mode and `blocked` in IPS mode. This is the clearest proof of the difference between IDS and IPS.
- `nmap -sV` probes (for example `GET http://www.google.com`, `CONNECT`, raw TLS) still reached the server. They have no signature in my drop policy. A signature-based IPS blocks what it recognizes, not "everything from nmap".
- The rate-based SSH rule started dropping repeated SSH connections. That is why nmap got one SSH host key instead of two.

---

### Stage 5: Logs to the SIEM

**What I did**
- Installed the `os-wazuh-agent` plugin on OPNsense and enrolled it to the Wazuh manager.
- Enabled **Intrusion detection events** (Suricata `eve.json`) and the **filter** application (firewall logs).
- Left **active response off**. In this project only firewall rules and Suricata decide what is blocked.
- Tested a real firewall log line with `wazuh-logtest` before writing anything:

```text
**Phase 2: Completed decoding.
        name: 'pf'
        action: 'block'
        dstip: 'siem'
        dstport: '443'
        srcip: 'attacker'
**Phase 3: Completed filtering (rules).
        id: '87701'
        description: 'pfSense firewall drop event.'
```

The built-in `pf` decoder already reads OPNsense filterlog (same format as pfSense). So I did not need a custom decoder, only one custom rule:

```xml
<group name="opnsense,firewall,">
  <rule id="100300" level="6">
    <if_sid>87701</if_sid>
    <srcip><ATTACK_NET_CIDR></srcip>
    <description>OPNsense: zablokowany ruch z segmentu ATTACK: $(srcip) -> $(dstip):$(dstport)</description>
    <mitre>
      <id>T1046</id>
    </mitre>
    <group>firewall_block,attack_segment,</group>
  </rule>
</group>
```

Replace `<ATTACK_NET_CIDR>` with your attacker subnet. The description is in Polish ("blocked traffic from the ATTACK zone"), as deployed in my lab. The file is in [`wazuh/local_rules_opnsense.xml`](wazuh/local_rules_opnsense.xml).

**Why the agent and not plain syslog?** Wazuh's built-in Suricata rules expect EVE JSON. Suricata alerts sent over syslog need a custom decoder. The agent reads `eve.json` directly, so the built-in rules work.

**Why a custom rule?** The built-in rule (87701) says only "pfSense firewall drop event". My rule raises the level for the attacker zone, puts the addresses in the description and maps the event to MITRE ATT&CK **T1046 Network Service Discovery**.

![OPNsense agent in Wazuh](img/d5-wazuh-opnsense-agent.png)

*The firewall is an active Wazuh agent (FreeBSD). The MITRE panel already shows "Discovery" from my rule.*

![Suricata events in Wazuh](img/d5-wazuh-suricata-events.png)

*Suricata alerts from the firewall agent in Wazuh (rule 86601).*

![Suricata alert details in Wazuh](img/d5-wazuh-suricata-alert-details.png)

*One Suricata alert in Wazuh: signature, SID 2009358, action `blocked`, User-Agent and interface.*

![Firewall alert 100300 in Wazuh](img/d5-wazuh-firewall-alert-100300.png)

*A firewall block in Wazuh: raw `full_log`, decoder `pf`, my rule 100300, level 6, MITRE Discovery / T1046.*

---

### Stage 6: Documentation

- Wrote this README with the rule table, diagram and evidence.
- Masked all screenshots: lab addresses replaced with role names, MAC addresses, SSH host keys and serial numbers covered. Every image checked by hand.

---

## Problems and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| Firewall rules did not work at first (ping still passed) | In the new OPNsense rule editor, **Save** does not activate a rule | Click **Apply** after every change |
| Planned IDS test site (testmynids.org) returned a "domain for sale" page | The domain expired | Built the same test inside the lab: a file with `uid=0(root)` served from the target |
| `nmap` said "Host seems down" | The firewall blocks ping and ports 80/443 to the target, so nmap's host discovery failed | Used `-Pn`. This also shows the firewall hides the host from normal discovery |
| Risk: scans from the attacker might give no alerts | By default Suricata treats all private networks as "home". ET SCAN rules match `EXTERNAL → HOME`, and the attacker was "home" too | Set Home networks to `LAB_LAN` only. LAN is protected, ATTACK is external |
| Risk: IPS mode on virtio NICs | Older reports say Netmap IPS on virtio can stop all traffic | Prepared fallbacks (emulated netmap mode, e1000 NIC, Divert mode). Not needed: Netmap worked on the first try |
| OPNsense plugin install failed | Plugins need the latest base version | Updated OPNsense to the latest patch release first, then installed the plugin |
| Suricata alerts reached Wazuh, firewall logs did not | The agent log said the firewall log file did not exist. My first save of the "Applications" field did not stick | Selected **filter** again, saved, restarted the agent. The file appeared and logs started to flow |
| Expected to write a custom decoder for OPNsense firewall logs | — | Tested first with `wazuh-logtest`. The built-in `pf` decoder already reads OPNsense filterlog, so I only needed one rule |
| I tested my new rule and got the old result | I ran the restore command for my backup by mistake | Added the rule again, restarted the manager, tested again |

---

## How to reproduce

1. **Network:** create three bridges in Proxmox (WAN, LAB_LAN, ATTACK_NET). The attacker bridge gets no host address.
2. **Firewall:** install OPNsense with three NICs. Create the aliases and rules from [Stage 2](#stage-2-firewall-rules-default-deny). Click **Apply**.
3. **Attacker:** create a Debian container on the ATTACK_NET bridge and install `nmap hydra curl`.
4. **Suricata IDS:** disable hardware offloading and reboot. Enable Suricata on the ATTACK interface only. Set Home networks to your LAN subnet. Download ET Open `scan`, `attack_response`, `exploit`, `policy` and `web_server`.
5. **Test IDS:** on the target, serve a file containing `uid=0(root) gid=0(root) groups=0(root)` with `python3 -m http.server 8080`. From the attacker, fetch it with `curl` and run `nmap -Pn -sV -sC -O -p 22,8080 <target>`. Check the Alerts tab.
6. **Suricata IPS:** add a policy `scan` + `attack_response`: Alert → Drop. Switch the capture mode to Netmap (IPS). Repeat the tests and watch the target's web server log.
7. **SIEM:** install `os-wazuh-agent` on OPNsense. Enable *Intrusion detection events* and the *filter* application. Add the rule from `wazuh/` to `local_rules.xml` on the manager and restart it. Check with `wazuh-logtest`, then search for `rule.groups: suricata` and `rule.id: 100300`.

---

## Tools

Proxmox VE · OPNsense · Suricata (ET Open) · Wazuh · nmap · curl
