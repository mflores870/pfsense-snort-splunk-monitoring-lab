# Network Traffic Monitoring with pfSense, Snort, and Splunk

A guided cybersecurity lab exploring firewall logging, intrusion detection, and search-based analysis in a simulated network.

## Skills practiced

- Reviewed pfSense system and firewall logs.
- Configured Snort monitoring on LAN and DMZ interfaces.
- Reviewed ICMP alerts and used Splunk to search indexed Snort events.
- Examined a simulated breach and identified opportunities to improve internal traffic visibility.

## Evidence

### Snort interface status

The LAN interface shows Snort status and its blocking mode. Blocking was disabled in this lab view.

![Snort interface status](snort-interface-status.png)

### Snort alerts

The active log shows ICMP alert entries. Source and destination addresses have been removed.

![Redacted Snort alerts](snort-alerts.png)

### Splunk search

A search for Snort shows matching events in the selected time range.

![Splunk search summary](splunk-search.png)

## What I learned

Logs are more useful when important details can be filtered consistently. In my lab analysis, I recommended extracting destination IP, destination port, and classification fields and considering alerts for suspicious internal traffic.

## Scope

This was a guided training lab. Screenshots are cropped and redacted for public viewing. The breach discussed in the exercise was simulated.
