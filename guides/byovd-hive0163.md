# BYOVD - Hive0163

**Malware Analysis** · Hard · Guided walkthrough

## Which name was used locally for the downloaded script?

**Evidence to open** — PowerShell Operational logs, process creation and registry evidence

## Follow the evidence

1. Search HostApplication records for the script host and compare the source filename with the local destination. Check which name the script host received.

2. Review repeated connection errors and separate the remote address from its port. Preserve the error result alongside the timestamp.

3. Find the Run key change and compare the value name with its data. Look for a later process launch to assess whether persistence worked.

### Distinguish the local script from its source

In Event Viewer, open the XML view of the PowerShell event. Compare the download destination with the path in the next script host’s command line. In Registry Explorer, use the account hive associated with that launch. Read the Run entry’s Name and Data columns separately.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Local name | `up…js` | The local path and remote resource have different basenames. |
| Remote port | `44••` | Check the repeated error messages for the destination socket. |
| Run entry | `Node…Check` | Use the value name. The data field describes what would launch. |

</details>

## Interpretation

A Run entry shows configuration. A matching process event after a later logon would establish execution.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/byovd-hive0163/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
