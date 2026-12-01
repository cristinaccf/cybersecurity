# 🌐 Shodan

Shodan is a search engine for Internet-connected devices and services. Unlike traditional search engines, which index web pages, Shodan collects information about exposed services, ports, banners and devices.

It is useful for OSINT, infrastructure reconnaissance and security assessments.

## 🎯 What Can Shodan Find?

- Exposed services and open ports.
- Web servers and databases.
- Routers, cameras and IoT devices.
- Service banners and version information.
- SSL/TLS certificates.
- Geographical and network information.

## 🔍 Basic Search Filters

| Filter | Description | Example |
|---|---|---|
| `port:` | Search by port | `port:22` |
| `hostname:` | Search by hostname | `hostname:example.com` |
| `domain:` | Search by domain | `domain:example.com` |
| `ip:` | Search by IP address | `ip:8.8.8.8` |
| `net:` | Search an IP range or CIDR | `net:8.8.8.0/24` |
| `org:` | Search by organization | `org:"Example Organization"` |
| `country:` | Filter by country code | `country:ES` |
| `city:` | Filter by city | `city:Madrid` |
| `product:` | Search for a product or service | `product:Apache` |
| `os:` | Filter by operating system | `os:Linux` |
| `ssl:` | Search SSL-related information | `ssl:example.com` |

## 🧪 Practical Examples

### 1. Search for SSH services
```text
port:22
```

### 2. Search for web servers
```text
port:80 product:Apache
```

### 3. Search for services associated with a domain
```text
hostname:example.com
```

### 4. Search for systems belonging to an organization
```text
org:"Example Organization"
```

### 5. Search for devices in Spain
```text
country:ES
```

### 6. Search for a specific IP range
```text
net:192.0.2.0/24
```

*The examples use documentation or placeholder values where appropriate. Replace them only with assets you own or are authorized to assess.*

## 🖥️ Using Shodan from the Command Line

Shodan provides a Python-based CLI.

### Installation

```bash
python3 -m pip install shodan
```

On Kali or other distributions that enforce externally managed Python environments, use a virtual environment:

```bash
python3 -m venv shodan-env
source shodan-env/bin/activate
pip install shodan
```

### Configure API Key

Obtain an API key from your Shodan account.

```bash
shodan init YOUR_API_KEY
```

### Useful Commands

| Command | Description |
|---|---|
| `shodan info` | Displays account information |
| `shodan search QUERY` | Searches Shodan |
| `shodan host IP` | Displays information about an IP |
| `shodan count QUERY` | Counts matching results |
| `shodan stats QUERY` | Displays statistics for a query |

Examples:

```bash
shodan info
shodan search "hostname:example.com"
shodan host 8.8.8.8
shodan count "port:22"
```

## 📊 Understanding Shodan Results

A typical Shodan result may include:

- IP address.
- Port number.
- Hostname.
- Organization.
- Geographic location.
- Operating system (when detected).
- Service banner.
- Product and version information.

A **banner** is information returned by a service when Shodan connects to it. It can reveal the software running behind a particular port.

## ⚠️ Limitations and Considerations

- Shodan does not provide a complete inventory of the Internet.
- Results can be outdated.
- An open port does not automatically indicate a vulnerability.
- Product versions may be incorrectly identified.
- Some features and API queries require a paid subscription.
- Do not attempt to access or interact with systems without authorization.

## ⚡ Quick Reference

| Goal | Command |
|---|---|
| Account information | `shodan info` |
| Search services | `shodan search QUERY` |
| Inspect an IP | `shodan host IP` |
| Count results | `shodan count QUERY` |
| Filter by port | `port:PORT` |
| Filter by domain | `domain:example.com` |
| Filter by organization | `org:"NAME"` |

## 🔗 Resources

- [Shodan](https://www.shodan.io/)
- [Shodan Documentation](https://help.shodan.io/)
- [Shodan CLI Documentation](https://cli.shodan.io/)
