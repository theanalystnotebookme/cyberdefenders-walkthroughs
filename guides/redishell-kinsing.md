# RediShell - Kinsing

**Network Forensics** · Easy · Guided walkthrough

## Which host was the service, and which was the external client?

**Evidence to open** — Wireshark, monitor.pcap and TCP stream numbers

## Follow the evidence

1. Start with frame 13 in TCP stream 0. Identify which endpoint accepts the connection and which initiates it.

2. Compare the same two addresses across streams 0–2. Inspect response headers for the product string and version.

3. Review the preserved POST body in frame 228, stream 5, as text. Keep the requested file distinct from any response showing its contents.

### Read both sides of a stream

Apply `tcp.stream eq 0` in Wireshark. Select the first HTTP response and expand its headers. Compare the source of that response with the destination of the request. Repeat for streams 1 and 2. Use `frame.number eq 228` to jump to the later request and inspect the following response in the same stream.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Service endpoint | `172.16.10.…` | The service sends the HTTP response. |
| Client | `185.220.…` | Confirm which peer initiates the exchanges. |
| Application | `J…` · `2.38…` | Use product-specific response headers to distinguish the application from the web server. |

</details>

## Interpretation

There are gaps in the capture. Container runtime and host records would be needed to confirm later changes outside the service.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/redishell-kinsing/) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
