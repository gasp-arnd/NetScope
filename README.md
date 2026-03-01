# NetScope

A simple IP lookup tool that pulls data from multiple public sources and displays everything in one place.

## What it does

Paste any IPv4 or IPv6 address and get:

- Geolocation (country, city, coordinates, timezone)
- Network info (ISP, ASN, hostname, CIDR)
- Open ports and known CVEs via Shodan
- Reputation check across 90+ vendors via VirusTotal
- Abuse reports and confidence score via AbuseIPDB
- WHOIS / RDAP registration data
- Proxy, VPN, datacenter and Tor exit node detection
- Overall risk score combining all sources

## Usage

Just open `netscope.html` in a browser. No install, no server, no dependencies.

Enter an IP address and hit Lookup. Use the "My IP" button to analyze your own address.

## APIs used

| Source | Data | Key required |
|---|---|---|
| ipapi.co | Geolocation, ISP, ASN | No |
| ip-api.com | Proxy/VPN/mobile detection | No |
| ipwho.is | Supplemental geo data | No |
| Shodan | Open ports, CVEs | Yes |
| VirusTotal | Threat reputation | Yes |
| AbuseIPDB | Abuse history | Yes |

## Notes

This is a single HTML file with no backend. API keys are stored in the file itself — don't share the file publicly if you care about that.

All data comes from public sources. Nothing is stored or logged.

---

Made by [haunt.gg/gasp](https://haunt.gg/gasp)
