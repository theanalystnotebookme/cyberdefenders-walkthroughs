# Satisfaction

**Malware Analysis** · Hard · Guided walkthrough

## How can failed login attempts be distinguished from successful access?

**Evidence to open** — Wireshark and Satisfaction_evidence.pcapng

## Follow the evidence

1. Identify the survey application from response content and paths. Follow a normal login exchange to learn what failure looks like.

2. Group repeated login submissions by client and route. Compare response bodies, redirect targets and authenticated follow-up requests. Keep credentials out of notes.

3. Find the first sequence that reaches an authenticated page. Read the capture clock in UTC and compare it with the earlier burst.

### Confirm an authenticated session

In Wireshark, filter `http.request.method == "POST"` and identify the recurring login route. Open the corresponding response from the HTTP details. Compare the next request and response for the same session against a known failed exchange. Avoid copying cookies or form values.

## Check your answers

<details>
<summary>Reveal partial answers and verification steps</summary>

| Finding | Partial answer | How to verify |
| --- | --- | --- |
| Application | `L…Survey` | Compare branding with application paths. |
| First repeated attempts | `2025-11-30 15:1• UTC` | Use the start of the repeated sequence. |
| Successful access | `15:2• UTC` | Confirm access to a protected page before recording the login time. |

</details>

## Interpretation

An HTTP 200 response may contain another login form. The response content and next request are decisive.

[Open this lab](https://cyberdefenders.org/blueteam-ctf-challenges/satisfaction) · [CyberDefenders](https://cyberdefenders.org/) · [All guides](../README.md)
