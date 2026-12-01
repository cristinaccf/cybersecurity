# 🌐 Censys

Censys is an Internet intelligence platform used to discover and investigate Internet-connected hosts, services, certificates and web properties.

It collects information about publicly exposed infrastructure, allowing security researchers to identify services, technologies, network information and digital certificates.

## 🎯 Main Datasets

| Dataset | Description |
|---|---|
| Hosts | IP addresses, open ports, services and operating systems |
| Certificates | SSL/TLS certificates and associated domains |
| Web Properties | Websites, HTTP services and web technologies |

## 🔍 Censys Query Language (CenQL)

Censys uses CenQL to search and filter its datasets.

### Basic Operators

| Operator | Description |
|---|---|
| `=` | Exact match |
| `:` | Contains / tokenized search |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `and` | Both conditions must match |
| `or` | Either condition must match |
| `not` | Excludes matching results |
| `()` | Groups conditions |

## ⚡ Common Search Filters

### Host Filters

| Filter | Description | Example |
|---|---|---|
| `host.ip` | IP address | `host.ip = "8.8.8.8"` |
| `host.services.port` | Open service port | `host.services.port = "443"` |
| `host.services.protocol` | Service protocol | `host.services.protocol = "SSH"` |
| `host.location.country` | Country | `host.location.country = "Spain"` |
| `host.location.city` | City | `host.location.city = "Madrid"` |
| `host.operating_system.product` | Operating system | `host.operating_system.product = "Linux"` |

### Certificate Filters

| Filter | Description | Example |
|---|---|---|
| `cert.names` | Certificate domain names | `cert.names = "example.com"` |
| `cert.parsed.subject_dn` | Certificate subject | `cert.parsed.subject_dn: "example.com"` |
| `cert.parsed.issuer_dn` | Certificate issuer | `cert.parsed.issuer_dn: "Let's Encrypt"` |

### Web Property Filters

| Filter | Description | Example |
|---|---|---|
| `web.port` | Web service port | `web.port = "443"` |
| `web.endpoints.http.status_code` | HTTP response status | `web.endpoints.http.status_code = "200"` |

## 🧪 Practical Search Queries

### 1. Find hosts with an open port

```text
host.services.port = "443"
```

### 2. Find SSH services

```text
host.services.protocol = "SSH"
```

### 3. Find Linux hosts

```text
host.operating_system.product = "Linux"
```

### 4. Search by country

```text
host.location.country = "Spain"
```

### 5. Find hosts with a specific domain in their certificates

```text
host.services.cert.names = "example.com"
```

### 6. Search for certificates associated with a domain

```text
cert.names = "example.com"
```

### 7. Combine multiple conditions

Find hosts running SSH on port 22:

```text
host.services: (port = "22" and protocol = "SSH")
```

### 8. Exclude a particular port

```text
host.services.port = "443" and not host.services.port = "80"
```

### 9. Search for HTTP services

```text
host.services.protocol = "HTTP"
```

### 10. Search within an IP range

```text
host.ip: "192.0.2.0/24"
```

*The IP range above is reserved for documentation and examples.*

## 🔎 Full-Text Search

You can also search for a term without specifying a field.

Example:

```text
"example.com"
```

This searches across supported record fields. Full-text search has dataset-specific behavior, particularly for certificates.

## 🖥️ Viewing Individual Assets

Censys allows you to inspect individual assets directly.

Examples:

| Asset | Lookup |
|---|---|
| Host | `8.8.8.8` |
| Web property | `example.com:443` |
| Certificate | SHA-256 certificate fingerprint |

## 📊 Understanding Search Results

Host results can include:

- IP address.
- Autonomous system information.
- Geographic information.
- Open ports.
- Detected protocols.
- Service banners.
- Software and version information.
- TLS certificate details.

Certificate results can include:

- Subject and issuer.
- Validity period.
- Associated domain names.
- Certificate fingerprints.
- Signature algorithms.

Web property results can include:

- Hostname and port.
- HTTP response information.
- Web technologies.
- Page metadata.

## 🆚 Censys vs Shodan

| Feature | Censys | Shodan |
|---|---|---|
| Host discovery | Yes | Yes |
| Open ports | Yes | Yes |
| Service banners | Yes | Yes |
| SSL/TLS certificates | Yes | Yes |
| Certificate investigation | Strong | Available |
| Web properties | Dedicated dataset | Available through search |
| Search language | CenQL | Shodan filters |
| API access | Yes | Yes |

## ⚠️ Important Notes

- Search results represent observations made by Censys, not necessarily the current state of a host.
- An open port does not automatically indicate a vulnerability.
- Certificate relationships do not prove common ownership.
- Some features and API access depend on account permissions.
- Query syntax differs between the current platform and legacy Censys Search.
- Searching public records does not authorize accessing or testing the discovered systems.

## ⚡ Quick Reference

```text
host.services.port = "443"
host.services.protocol = "SSH"
host.location.country = "Spain"
host.operating_system.product = "Linux"
host.services.cert.names = "example.com"
cert.names = "example.com"
web.port = "443"
host.services: (port = "22" and protocol = "SSH")
host.ip: "192.0.2.0/24"
```

## 🔗 Resources

- [Censys Platform](https://search.censys.io/)
- [Official Documentation](https://docs.censys.com/)
- [Censys Query Language](https://docs.censys.com/docs/censys-query-language)
- [Platform Quick Start](https://docs.censys.com/docs/platform-quickstart-guide)
- [Censys API](https://search.censys.io/api)
