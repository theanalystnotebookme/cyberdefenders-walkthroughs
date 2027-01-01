# GhostConnect - TA583

**Threat Hunting** · Easy · Guided walkthrough

## How did the verification page lead to two different child processes?

**Evidence to open** — Chrome History and Downloads, Sysmon and filesystem records

## Follow the evidence

1. Match the browser visit to the download using the referring page and time. Record the page path and downloaded filename separately.

2. Locate the script host and order its direct child events by start time. Verify the parent GUID for each one.

3. Compare browser titles with the process sequence and locate the later executable under Downloads. Avoid reopening the saved URLs.

### Reconstruct the process tree

In Sysmon Event ID `1`, locate the script filename in `CommandLine` and copy the script host’s `ProcessGuid`. Find records whose `ParentProcessGuid` matches it on the same workstation. Sort by `UtcTime` and use the record number to check close timestamps within the same channel.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Delivery path | `/down…php` | Read the URL path before the download. |
| Downloaded file | `E-…vbs` | Check the final path in Chrome Downloads. |
| Children in order | `p…exe` then `c…exe` | Check that both launches have the same direct parent. |

</details>

## Interpretation

A staged ZIP indicates local collection. Look for outbound bytes before concluding that it left the workstation.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/ghostconnect-ta583/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
