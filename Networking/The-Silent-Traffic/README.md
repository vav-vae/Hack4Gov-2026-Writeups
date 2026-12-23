# The Silent Traffic

**Bobss** · Hack4Gov 5 Regional Qualifiers 2026 · Networking · 30 points

The brief in `silent.txt` asks us to find a hidden message in traffic from a compromised workstation. The expected format is `H4G{flag}`. The clue that tied this brief to `malicious_traffic.pcapng` was sitting in frame 9.

## Start with the echo requests

Open the capture in Wireshark. Of 56 frames, 32 are ICMP, but only 10 are Echo Requests. Apply this display filter to read those requests in capture order.

```text
icmp.type == 8
```

Why requests only? An Echo Reply normally copies the request’s data. Frames 9 and 10 contain the same text. Reading both would duplicate the first fragment.

## Read the payload bytes

Select frame 3, expand **Internet Control Message Protocol**, and select **Data**. The ASCII column in the packet bytes pane reads `health-check`. Now select frame 9. The first four bytes are `48 34 47 7b`, which spell `H4G{`. That gives us a starting point we can check against the brief.

Here are all ten requests in frame order. The bold rows carry the message.

| Frame | ASCII payload |
|---:|---|
| 3 | `health-check` |
| **9** | **`H4G{icmp_`** |
| 15 | `system-status-ok` |
| **19** | **`whisper`** |
| 23 | `network-check` |
| **29** | **`s_are_`** |
| 37 | `host-alive` |
| **39** | **`_hidden}`** |
| 43 | `connectivity-test` |
| 51 | `monitoring-active` |

## Reassemble the message

Between the opening and closing braces, every other request carries a fragment. Frame 19 ends in `whisper` and frame 29 starts with `s`, completing the word. The boundary between frames 29 and 39 is easy to misread. Each contributes an underscore, so the literal result has **two consecutive underscores**.

```text
H4G{icmp_whispers_are__hidden}
```

This is the byte-for-byte reconstruction from the capture. I haven’t verified it against the scoring platform.

The key lesson is to inspect what each echo carries. A protocol count tells us how many messages were exchanged, but the bytes explain why these four matter.

---

Shared with DICT permission after challenge retirement. [Back to the challenge index](../../README.md)
