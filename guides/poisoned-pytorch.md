# Poisoned PyTorch

**Threat Hunting** · Medium · Guided walkthrough

## Where did routine development activity turn into a hidden shell?

**Evidence to open** — PowerShell history and Sysmon process and network events in Splunk

## Follow the evidence

1. Find the training script in history, then verify its complete path against the Python command line in Sysmon Event 1.

2. Follow parent process records back from PowerShell on the same host. Compare the intermediary component with the editor and interpreter processes.

3. Sort matching hidden shell events by UTC time. Check the earliest event against the network destination and look for later file and Run key changes.

### Follow the parent process in Splunk

Start with `EventCode=1` or the equivalent event field in the lab export. For each suspicious shell, take `ParentProcessGuid` and find the creation event with that `ProcessGuid`. Repeat until you reach the editor or interpreter. Compare the earliest shell with network events for the same process.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Project | `torch-…` | Read the folder containing the training script. |
| Language server | `jedi… 3.••.•` | Check the component name and version in the command line. |
| First matching shell | `2026-02-02 01:••:•• UTC` | Sort by event creation time. |

</details>

## Interpretation

A hidden shell in a developer session warrants review. Confirm the process lineage and network activity before drawing a conclusion.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/poisoned-pytorch) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
