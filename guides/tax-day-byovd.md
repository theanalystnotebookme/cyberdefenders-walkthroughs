# Tax Day - BYOVD

**Endpoint Forensics** · Medium · Guided walkthrough

## Which tax form download was an installer, and when did Defender first respond?

**Evidence to open** — Browser download database, Windows process events and Defender Operational log

## Follow the evidence

1. Read the download table in time order. Compare target_path, tab_url and download_url. One row points to an MSI among ordinary tax PDFs.

2. Use process records to check the installer launch separately. Compare subsequent service registrations with the installer window.

3. Filter the Defender log to events 1116 and 1117. Read the times in ascending order even if the viewer lists newest first. Distinguish detection from action.

### Separate download, launch and detection

In the browser export, compare the saved extension with the file the page advertised. In Event Viewer, open the XML for each matching Defender event and record `TimeCreated` alongside the resource path. Pair the first relevant 1116 detection with the corresponding 1117 action by threat and resource.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Download | `form_…msi` | Check the final filename after any redirects. |
| Service registrations | `At…` and `Sp…` | Check the service names and binary paths during the installer window. |
| First detection | `2026-04-30 19:••` | Use the displayed lab clock and check its offset before converting. |

</details>

## Interpretation

Preserve each viewer’s clock settings. Verify the Defender viewer’s UTC offset before comparing clocks.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/tax-day-byovd) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
