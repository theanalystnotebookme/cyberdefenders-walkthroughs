# Rhadamanthys

**Endpoint Forensics** · Medium · Guided walkthrough

## Which document preceded the unusual Word child process?

**Evidence to open** — LECmd exports, Office Recent links and Sysmon events

## Follow the evidence

1. Compare Office Recent and Windows Recent link targets around 14:19:38–14:19:41 on 8 April 2026. Read the target filename rather than the shortcut name.

2. In Sysmon process events find WINWORD.EXE as the parent in that window. Keep the child’s process ID and GUID.

3. Match the child to network events by host and process GUID where available. If using a PID, bound it by process lifetime.

### Connect Word to a network event

In Event Log Explorer, filter Sysmon Event ID `1` by `ParentImage` ending in `WINWORD.EXE`. Copy the child’s `ProcessGuid`. Filter Event ID `3` on the same machine for that GUID and read `DestinationIp`. If several peers appear, retain their timestamps and check which connection follows the launch.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Recent target | `Copy of … Questions.docx` | Compare the target paths in both Recent folders. |
| Child image | `run…exe` · PID `20••` | Read the child row’s Image and ProcessId. |
| External peer | `35.158.…` | Check the connection direction in the matching network event. |

</details>

## Interpretation

The shortcut alone proves neither malicious content nor network activity. Each conclusion comes from a different record.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/rhadamanthys/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
