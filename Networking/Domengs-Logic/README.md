# Domeng’s Logic

**Bobss** · Hack4Gov 5 Regional Qualifiers 2026 · Networking · 100 points

> Patterns pretend to be random, but every choice leaves a trace.

The flag format is `H4G{IPAddress}`. A single DNS exchange can show three different addresses. Which one represents the host making the choices?

This walkthrough uses the original competition file, `Domengs.pcap`. The capture, addresses and packet results stay on your machine. Open the capture in Wireshark, or run the following PowerShell commands from its folder with TShark on your PATH.

## Start with the question

In Wireshark, apply `dns.flags.response == 0`. This keeps requests. On those rows the source is the client and the destination is the resolver. Including replies would mix those two roles in a source count.

## Compare repetition across clients

A busy client might simply be refreshing the same few services. Count both the number of requests and the number of distinct names for each source. Here’s a way to do that in one pass through the capture.

```powershell
$rows = tshark -r Domengs.pcap -Y 'dns.flags.response == 0' -T fields -e ip.src -e dns.qry.name |
    ConvertFrom-Csv -Delimiter "`t" -Header Client, Query

$summary = $rows | Group-Object Client | ForEach-Object {
    $distinct = @($_.Group.Query | Sort-Object -Unique).Count
    [pscustomobject]@{
        Client = $_.Name
        Requests = $_.Count
        DistinctNames = $distinct
        Repeats = $_.Count - $distinct
    }
}
$summary | Sort-Object DistinctNames -Descending | Select-Object -First 10
```

Read the columns together. As an illustration, two clients could each make 30 requests. If one asks for three names, it has 27 repeats. If the other asks for 30 different names, it has zero. The request count alone hides that difference. A client with just one request also has zero repeats, so check the sample size.

## Check the replies in Wireshark

Select a client worth investigating from the table. Replace `CLIENT_IP` with its address in each display filter.

| Question | Display filter |
|---|---|
| Which names did it ask about? | `dns.flags.response == 0 && ip.src == CLIENT_IP` |
| Which replies reported a nonexistent name? | `dns.flags.response == 1 && ip.dst == CLIENT_IP && dns.flags.rcode == 3` |
| Which replies reported no error? | `dns.flags.response == 1 && ip.dst == CLIENT_IP && dns.flags.rcode == 0` |

Notice the switch from source to destination. The reply travels back to the client. Expand **Domain Name System → Answers** to see whether a reply actually returned an address. A NOERROR status by itself does not guarantee an IPv4 answer.

## Choose the address

My reading of the clue is that the choices are the names being requested. I’d therefore choose the **querying client** whose pattern stands apart across many requests. The resolver answers those questions, and an address in the answer describes a destination. Neither tells you who made the sequence of choices.

Use the client’s source address inside `H4G{IPAddress}`. This interpretation hasn’t been checked against the competition scoreboard.

---

Published with DICT permission after challenge retirement. [Back to the repository](../../README.md)
