# CursorJack

**Endpoint Forensics** · Easy · Guided walkthrough

## Why did the tag fields look empty in the first CloudTrail table?

**Evidence to open** — Edge History, the editor’s mcp.json and AWS CloudTrail RunInstances events

## Follow the evidence

1. Compare the browsing time with the editor configuration. Read the server key under mcpServers as text. Do not activate the integration.

2. Filter RunInstances by the same identity and source. Count the distinct regions and verify instance IDs in the responses before treating requests as instance counts.

3. Inspect one request as structured JSON. Expand tagSpecificationSet, then items, then tags. Compare the resulting key and value with the initially blank columns.

### Recover nested instance tags

Expand each element under `requestParameters.tagSpecificationSet.items`. Select the entry whose resource type is `instance` and inspect its tags. Compare these against a volume entry if present. Count unique returned instance IDs by region and exclude failed requests.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Editor label | `AWS …` | Read the configuration key exactly as stored. |
| Scope | `1•` instances across several regions | Count returned IDs separately from distinct region names. |
| Instance tag | `Name = prod-…` | Copy the value from the same object as the key. |

</details>

## Interpretation

A blank column can be a parsing error. Inspect the original event shape before reporting missing metadata.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/cursorjack) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
