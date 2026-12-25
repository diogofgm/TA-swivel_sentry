---
layout: default
title: Configuration
nav_order: 5
---

# Configuration

## Configure Splunk

- Configure a new index (e.g. swivel) for the new logs
- Configure inputs

### Receiving syslogs on Splunk

{: .important }
> It's recommended to use a separate and dedicated syslog solution (e.g. rsyslog, syslog-ng, SC4S, etc).

- Configure new UDP port (e.g. 514) pointing to the new index using the "sentry" sourcetype

```
[udp://<ip_address>:<port>]
connection_host = ip
index = swivel
sourcetype = sentry
disabled = 0

```


### Monitoring log files
- Configure a new file monitor input pointing to the new index using the "sentry" sourcetype

{: .note }
> For events with an RFC 5424 style timestamp use the `sentry:rfc5424` sourcetype instead.
