# 🕵️ theHarvester

theHarvester is an OSINT tool used to collect publicly available information associated with a domain.

It can discover email addresses, hostnames, IP addresses and other infrastructure-related information using external data sources.

## 🔍 Basic Syntax

```bash
theHarvester -d DOMAIN -b SOURCE
```

| Option | Description |
|---|---|
| `-d` | Target domain |
| `-b` | Data source or provider |
| `-f` | Save results to a report |
| `-h` | Display help |

## ⚡ Common Commands

### 1. Discover information about a domain

```bash
theHarvester -d example.com -b crtsh
```

### 2. Query multiple sources

```bash
theHarvester -d example.com -b crtsh,certspotter
```

### 3. Save results

```bash
theHarvester -d example.com -b crtsh,certspotter -f report
```

### 4. Check available sources and options

```bash
theHarvester -h
```

## 📊 Information to Look For

| Finding | Description |
|---|---|
| Emails | Publicly discovered email addresses |
| Hosts | Associated hostnames and subdomains |
| IPs | IP addresses found in the results |
| Sources | Providers that returned information |

## 🧠 Important Notes

- Different sources provide different types of information.
- Some providers require API keys.
- Results can be incomplete or outdated.
- Start with a small number of sources instead of querying all providers.
- Passive providers still receive the domain you are searching for.
- DNS resolution options can generate additional network traffic.

## ⚡ Quick Reference

```bash
theHarvester -h
theHarvester -d example.com -b crtsh
theHarvester -d example.com -b crtsh,certspotter
theHarvester -d example.com -b crtsh -f report
```

## 🔗 Resources

- [GitHub](https://github.com/laramies/theHarvester)
- [Quick Start](https://github.com/laramies/theHarvester/blob/master/docs/wiki/Quick-Start.md)
