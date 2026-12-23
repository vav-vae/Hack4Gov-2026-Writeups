# SweeperSwipper

**Bobss** · Hack4Gov 5 Regional Qualifiers 2026 · Networking · 50 points

> The network’s been rough lately. Something feels off. I bet someone’s stirring up trouble again.

The first puzzle in `malicious_traffic.pcapng` is a counting problem. Wireshark’s protocol hierarchy shows **12 UDP frames** directly under IPv4. Type `udp` into the display filter and **24 frames** match. Where did the extra 12 come from?

## Read the first two frames together

Open the original challenge capture in Wireshark and apply `frame.number == 1 || frame.number == 2`. Expand the protocol tree in the packet details pane.

| Frame | Protocols from the outer IPv4 header inward |
| --- | --- |
| 1 | IPv4 → UDP → DNS |
| 2 | IPv4 → ICMP → IPv4 → UDP → DNS |

Frame 2 is an ICMP Destination Unreachable message (type 3, code 3). It quotes part of the datagram that prompted the error. Wireshark can read the UDP header inside that quotation, so the same display filter matches both frames. Counting the second frame as another DNS request would count the original traffic twice.

## Test that explanation across the capture

Clear the display filter and open **Statistics → Protocol Hierarchy**. Under the outer IPv4 header, the counts are 32 ICMP, 12 UDP and 12 TCP. That adds up to all 56 frames.

Now try these display filters one at a time. Check the displayed count at the bottom of Wireshark.

| Filter | Frames | What it counts here |
| --- | ---: | --- |
| `udp` | 24 | Any decoded UDP header, including a quoted one |
| `udp && !icmp` | 12 | UDP frames without an ICMP layer |
| `icmp.type == 3 && icmp.code == 3 && udp` | 12 | ICMP errors containing a quoted UDP header |
| `icmp.type == 8 || icmp.type == 0` | 20 | Echo requests and replies |

The last two rows account for all 32 ICMP frames. Only 20 are echo traffic. The other 12 explain the entire gap between the two UDP counts.

## What the TCP flags tell us

Frames 7 and 8 show another pattern. Frame 7 carries data with PSH and ACK set. Frame 8 has RST set. Across the capture, six frames have PSH and ACK set and six have RST set. No captured frame has SYN set.

A missing handshake matters when writing up an incident. I can describe the flags in this recording. I can’t tell from those flags alone what happened before recording began or whether an application session succeeded.

## What I’d put in the incident notes

The capture contains a mix of echo traffic, ICMP errors quoting UDP datagrams, and TCP data and resets. The clearest finding is that a protocol filter can match a header inside an error report. Before treating a packet count as a count of events, check which layer matched.

This walkthrough covers the packet evidence. It leaves the technique identifier, port list and final flag unresolved.

---

Shared with DICT permission after challenge retirement. [Back to the challenge index](../../README.md)
