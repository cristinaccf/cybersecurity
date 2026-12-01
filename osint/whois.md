# 📋 WHOIS

WHOIS is a protocol used to retrieve registration information about domain names, IP address ranges and autonomous systems.

It is commonly used in OSINT to investigate domain ownership information, registrar details, registration dates and name servers.

## 🎯 What Information Can WHOIS Provide?

Depending on the domain registry and privacy settings, WHOIS records may contain:

- Domain name.
- Registrar.
- Registration date.
- Expiration date.
- Last update date.
- Domain status.
- Name servers.
- Registrant organization or contact information, when publicly available.

> **Important:** Many registrars use privacy protection or redact personal information. WHOIS does not necessarily reveal the identity of a domain owner.

## 🖥️ Using WHOIS in Kali Linux

### Installation

```bash
sudo apt update
sudo apt install whois
```

### Basic Usage

```bash
whois example.com
```

This retrieves the available registration information for the specified domain.

### Query an IP Address

```bash
whois 8.8.8.8
```

This can provide information about the organization or network responsible for an IP address range.

## 🔍 Useful Commands

| Command | Description |
|---|---|
| `whois DOMAIN` | Retrieves domain registration information |
| `whois IP` | Retrieves IP allocation information |
| `whois -h SERVER DOMAIN` | Queries a specific WHOIS server |
| `whois --help` | Displays help information |

## 🧪 Practical Examples

### 1. Investigate a domain

```bash
whois example.com
```

Look for:

- Registrar.
- Creation date.
- Expiration date.
- Name servers.
- Domain status.

### 2. Investigate an IP address

```bash
whois 8.8.8.8
```

Look for:

- Network range.
- Organization.
- Country.
- Abuse contact, if available.

### 3. Identify the registrar

```bash
whois example.com | grep -i registrar
```

### 4. Extract name servers

```bash
whois example.com | grep -i "name server"
```

*WHOIS output varies between registries and may not use identical field names.*

## 🔗 WHOIS and RDAP

RDAP (Registration Data Access Protocol) is the modern successor to WHOIS for structured registration data.

Key differences:

| WHOIS | RDAP |
|---|---|
| Traditionally text-based | Structured JSON responses |
| Output varies between servers | More standardized responses |
| Uses port 43 | Uses HTTPS |
| Limited standardization | Better support for standardized access and authentication |

RDAP is increasingly used by domain registries and regional Internet registries.

## ⚡ Quick Reference

| Goal | Command |
|---|---|
| Domain information | `whois example.com` |
| IP information | `whois 8.8.8.8` |
| Find registrar | `whois example.com \| grep -i registrar` |
| Find name servers | `whois example.com \| grep -i "name server"` |

## ⚠️ Limitations and Considerations

- Registration data may be redacted.
- Some records may be outdated.
- Different registries return different fields.
- WHOIS does not prove who operates a website.
- Use multiple sources to corroborate findings.

## 🔗 Resources

- [ICANN Lookup](https://lookup.icann.org/)
- [IANA](https://www.iana.org/)
- [RDAP](https://www.icann.org/rdap)
