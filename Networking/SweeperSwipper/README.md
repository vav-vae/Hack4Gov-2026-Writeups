# SweeperSwipper

**Bobss** · Hack4Gov 5 Regional Qualifiers 2026 · Networking · 50 points

The brief in `sweep.txt` describes a network that suddenly feels rough. The clearest clue in the recording is **when the traffic stops**. In a capture lasting almost 23 seconds, all 10,016 SYN-only packets arrive in the first 10.39 seconds.

## Check the recording

Open `17a11a51b899c8ca13717b13adcbccd653697869` directly in Wireshark. It’s a PCAP file even though its name has no extension. Under **Statistics → Protocol Hierarchy**, check for 21,107 frames, including 21,077 TCP frames. If you see just 56 frames, you have [The Silent Traffic](../The-Silent-Traffic/README.md).

## Plot the burst

Open **Statistics → I/O Graphs**, set the interval to one second and use packets as the vertical axis. Add a line for each filter below.

| Display filter | What the line counts |
|---|---|
| `tcp` | All captured TCP packets |
| `tcp.flags == 0x0002` | SYN alone, typically a request to start a connection |
| `tcp.flags == 0x0014` | RST and ACK together, typically a rejection or reset |

The two flag combinations account for 20,013 of the 21,077 TCP packets, about **95%**. At this scale the two lines can look like one. Toggle them individually and compare where they fall to zero.

## Verify the timing

I used the first whole second after the final SYN-only packet as the cutoff. Here’s the same comparison in TShark, reading the saved capture offline.

```powershell
$file = '17a11a51b899c8ca13717b13adcbccd653697869'
tshark -r $file -q -z 'io,stat,11,tcp.flags==0x0002,tcp.flags==0x0014,tcp'
```

| Time from capture start | SYN only | RST + ACK | All TCP |
|---|---:|---:|---:|
| 0 to under 11 s | 10,016 | 9,997 | 21,055 |
| 11 to under 22 s | 0 | 0 | 20 |
| 22 s to end | 0 | 0 | 2 |

TCP traffic continues after the burst ends. That matters because it rules out the simplest explanation for both lines going flat at once, that the recording itself ended.

## Interpretation

The concentrated burst of connection attempts and resets is consistent with **automated TCP scanning**. It gives an investigator a specific window to compare with firewall logs and any scheduled network checks. The recording alone doesn’t establish who initiated the activity or whether users experienced a slowdown.

One tempting shortcut is to subtract the reset count from the SYN count. That calculation compares packets. Retransmissions and unrelated connections can change the totals, so the difference is not a count of services.

This analysis covers detection and timing. It does not establish the requested technique identifier, accessible ports or final flag.

---

Shared with DICT permission after challenge retirement. [Back to the challenge index](../../README.md)
