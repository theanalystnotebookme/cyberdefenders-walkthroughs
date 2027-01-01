# Penumbra

**Endpoint Forensics** · Medium · Guided walkthrough

## Which local account changed after a fake support visit?

**Evidence to open** — Browser download history, local account records, Defender settings and file metadata

## Follow the evidence

1. Compare the support page title with its actual hostname. Align the download with the first installed remote desktop application.

2. Follow the logon and logoff script policy paths. Resolve the affected account by the last component of its SID and review its group membership.

3. Separate process exclusions from excluded folders. Count affected log channels only within the first clearing window.

### Trace a renamed account

In Registry Explorer, compare the account under `SAM\Domains\Account\Users\Names` with the corresponding numeric key. Convert the hexadecimal key name to decimal and compare it with the final component of the SID. For the exclusion count, keep one row per distinct process path.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Impersonating host | `tele…[.]windows-…[.]net` | Read the URL host in browser history, even if the title looks familiar. |
| Account | `G…` · RID `50…` | Use the RID to recover the original built-in identity. |
| Scope | Two independent counts | Group first by exclusion type, then by distinct cleared channel in the initial window. |

</details>

## Interpretation

A missing event is especially weak evidence after log clearing. Compare the channel files with the filesystem timeline.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/penumbra/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
