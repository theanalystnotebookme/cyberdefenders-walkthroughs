# ClickFix - VodkaStealer

**Threat Hunting** · Medium · Guided walkthrough

## How did a browser lure lead to a privileged service event?

**Evidence to open** — Browser records, RunMRU, process activity and service configuration

## Follow the evidence

1. Start with the browser connection before the fake CAPTCHA. Compare the Run history with shell creation under the same user session.

2. Follow the script filename into file and process records. Separate the initial website from the repeated destination after execution.

3. Compare the recorded service path with the file actually launched. Check its account and integrity level before describing a privilege change.

### Connect browser history to execution

Read the RunMRU list in the affected user hive. Use the value order to identify recent entries, then use process creation events for timing. Compare the service configuration with the child image path under the service manager. Check the account context on that specific event.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Initial web peer | `3.122.…` | Use the browser connection before the Run entry. |
| Script | `p…ps1` | Match the path across file and process records. |
| Service | `data…` | Check its image path for the corresponding `s…exe` file. |

</details>

## Interpretation

Searching only for browser child processes can miss a shell started through the Windows Run dialog.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/clickfix-vodkastealer) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
