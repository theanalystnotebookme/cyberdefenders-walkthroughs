# RaaS Unfold - RansomHub

**Threat Intel** · Medium · Guided walkthrough

## How do you separate ransomware identification from historical attribution?

**Evidence to open** — Supplied SHA-256, retained sample lookup and threat research notes

## Follow the evidence

1. Match the complete supplied hash to the saved lookup. Compare vendor labels while retaining the exact sample identity.

2. Locate the dated recruitment reference in the retained ESET research notes. Keep the date of the observed post separate from the article date.

3. Compare the lineage discussion in the Group-IB notes with the lab’s question about the immediate predecessor.

### Compare sample evidence and reporting

Create three rows in your notes for the sample, recruitment post and code lineage. For each row record the source, the date it describes and the claim it supports. Check whether a family name refers to the sample itself or an older variant discussed in the same article.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Sample family | `R…Hub` | Compare labels for the exact hash. |
| Recruitment | `2024-02-••` | Use the date attached to the post. |
| Predecessor | `K…t` | Trace the immediate link in the lineage. |

</details>

## Interpretation

Family identification cannot identify the individual affiliate behind an incident.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/raas-unfold-ransomhub) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
