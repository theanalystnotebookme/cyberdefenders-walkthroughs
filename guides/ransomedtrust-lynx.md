# RansomedTrust - Lynx

**Threat Hunting** · Hard · Guided walkthrough

## How did activity move between trusted forests?

**Evidence to open** — Splunk authentication records, process starts and archive creation events

## Follow the evidence

1. On BEACHHEAD filter successful remote interactive logons. Compare source addresses and account context to locate the first hands-on session.

2. Search network events on the affected hosts for repeated retrievals. Group by destination and distinguish these connections from the internal logon source.

3. Find the trust-discovery process and look for an archive written after it. Compare the filesystem event time with the embedded timestamp in the filename.

### Build a cross-host timeline

In Splunk, narrow the search to `BEACHHEAD` and Windows Security event `4624`. Inspect logon type `10`, then record the target account and source address. In a second view, group the network records by destination and count distinct originating hosts. Align both views to the same time zone.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Remote interactive session | `10.10.5.…` | Read the client address from the destination server’s logon event. |
| Shared destination | `52.58.…` | Check that more than one affected host contacted this peer. |
| Archive | `20260430…_B…zip` | Look under Windows Temp and confirm the creation time from the file event. |

</details>

## Interpretation

The Linux bridge had limited monitoring. Keep unobserved activity between the forests explicitly unresolved.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/ransomedtrust-lynx/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
