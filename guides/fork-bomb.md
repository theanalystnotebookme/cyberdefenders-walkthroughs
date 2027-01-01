# Fork Bomb - TeamPCP

**Endpoint Forensics** · Easy · Guided walkthrough

## Which package introduced a Python startup file?

**Evidence to open** — Linux syslog, rotated syslog, process command lines and wheel contents

## Follow the evidence

1. Search both syslog files for package update records on 7 April. Order the matches by event time, including rotated entries.

2. Find the expanded installation command in Linux process telemetry. Count filenames ending in .whl rather than the single wildcard in shell history.

3. Compare the new site-packages entry against the file manifest of the wheels. Read the startup file as text without importing the package.

### Link the startup file to its wheel

Open each wheel as an archive in a viewer. Search the `.dist-info/RECORD` entries for the startup filename. Compare the matched archive name and version with the expanded installation arguments. Keep the installation time separate from the first subsequent Python process.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| First update | `2026-04-07 16:••` | Sort across both log files. |
| Wheel count | `1•` | Count individual wheel arguments on the installation event. |
| Startup file | `lite…_init.pth` | Match its manifest entry to the package version. |

</details>

## Interpretation

The process burst explains availability impact. Collection or transfer of data needs separate evidence.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/fork-bomb-teampcp) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
