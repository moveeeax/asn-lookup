# asn-lookup

> Annotate a million log lines without a million network round trips.

**Status:** 🚧 In development

## Overview

Bulk resolve IP addresses to ASN, organization and country for log triage, with a local dataset so a million-line access log does not become a million lookups.

## Features

- Local prefix dataset, loaded once and refreshed on demand, so lookups never leave the host
- Longest-prefix match over a radix trie, keeping per-line cost flat as the log grows
- Streaming mode reads a log on stdin and appends ASN, organization and country per line
- Field selection by column, by common access-log format, or by a supplied regex
- Aggregate mode ranks the top ASNs and countries by request count for triage
- IPv4 and IPv6, with private and reserved ranges labelled rather than silently dropped

## Stack

Go + oschwald/maxminddb-golang for the local database, net/netip with a radix trie for prefix matching, cobra.

## Usage

```bash
asn-lookup --db asn.mmdb --field 1 --top 20 access.log
```

## License

MIT
