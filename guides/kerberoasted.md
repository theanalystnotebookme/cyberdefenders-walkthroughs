# Kerberoasted

**Threat Hunting** · Medium · Guided walkthrough

## Which ticket requests were followed by actual use of a service account?

**Evidence to open** — Domain controller Security events and endpoint logons in Splunk

## Follow the evidence

1. Filter Security events to 4769. Keep the requester, service name, client address and ticket encryption type in the same table.

2. Sort by time and compare requests made within milliseconds. Read the requesting account separately from the service names.

3. Search successful logons after the burst. Compare the service account and source address with the original requests and check the destination for service activity.

### Splunk check

```spl
index="kerberoasted" event.code=4769
| stats count by winlog.event_data.TicketEncryptionType
```

Use the table to identify encryption values present in the lab. Remove the stats line to recover the individual events for the requester and target comparison. An empty table can also mean that the field name differs in your export.

### Correlate ticket requests with logons

In the raw 4769 events, compare `TargetUserName`, `ServiceName` and `IpAddress`. For the subsequent 4624 events, look for the service identity in `TargetUserName`. Normalize IPv4-mapped addresses before comparing clients. Check the logon type and destination to rule out routine service activity.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Ticket type | `0x1…` | Map the observed code to its encryption name. A legacy value alone is weak evidence. |
| Requester | `j…e` | One requester appears against two distinct services. |
| Later logon | `SQL…` · `10.0.0.…` | Compare the client address across both event types. |

</details>

## Interpretation

The sequence supports investigation of account misuse. It does not show how the credential was obtained.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/kerberoasted/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
