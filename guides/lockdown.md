# Lockdown

**Network Forensics** · Easy · Guided walkthrough

## How can a packet capture distinguish scanning from a later interactive session?

**Evidence to open** — Wireshark and capture.pcapng

## Follow the evidence

1. In frames 74–2075 filter initial TCP SYNs without ACK. Group by source and target, then count distinct destination ports. Retransmissions should not increase the count.

2. Inspect SMB Tree Connect requests in the same conversation. Record the share names separately from file names. Follow the HTTP stream referencing the uploaded ASPX file.

3. For the later connection, identify the initial SYN and the listening side. Confirm the handshake and follow the stream to check whether data moved.

### Wireshark display filter

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

Start with the opening packets. Compare source and destination columns, then narrow the view to the host pair. Count unique destination ports, since multiple packets can represent one connection attempt.

### Validate the scan and follow-up

Narrow the opening filter with `&& frame.number >= 74 && frame.number <= 2075`. Add the TCP destination port as a column. Export the displayed rows and count distinct ports for each source and destination pair. Then inspect the HTTP User-Agent in frame 2131 for an independent clue about the client.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Probe source | `10.0.2.…` | Find the sender contacting many ports on the same target. |
| Web file | `s…aspx` | Compare the uploaded name with the later HTTP request path. |
| Listening port | `44••` | Confirm the destination port on the SYN matches the source port of the SYN-ACK. |

</details>

## Interpretation

The capture supports these network findings. Process ownership would require the separate memory evidence.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/lockdown/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
