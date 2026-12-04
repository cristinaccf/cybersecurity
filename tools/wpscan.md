# WPScan Cheat Sheet

## 1. Overview

**WPScan** is a WordPress security scanner used to identify potential vulnerabilities, enumerate WordPress components, and detect security-related information.

It can help identify:

- WordPress version.
- Installed themes and plugins.
- User accounts.
- Vulnerable components.
- Exposed configuration files and backups.
- Security-related misconfigurations.

**Important:** Only scan WordPress installations that you own or have explicit permission to assess.

Official resources:
- [WPScan GitHub](https://github.com/wpscanteam/wpscan)
- [WPScan Documentation](https://github.com/wpscanteam/wpscan/wiki)
- [WPScan Vulnerability Database](https://wpscan.com/)

---

## 2. Basic Syntax

```bash
wpscan --url https://example.com
```

Specify the target WordPress URL.

Useful options:

| Option | Description |
|---|---|
| `--url` | Target WordPress URL |
| `--verbose` | Display more information |
| `--no-update` | Skip database updates |
| `--random-user-agent` | Use a random User-Agent |
| `--user-agent VALUE` | Specify a custom User-Agent |
| `--force` | Force WPScan to scan a target even if WordPress is not detected |
| `--format FORMAT` | Output format: cli, json |
| `-o FILE` | Save results to a file |

Example:

```bash
wpscan --url https://example.com --verbose
```

---

## 3. WordPress Detection

WPScan attempts to identify whether the target is running WordPress and retrieve information about its installation.

```bash
wpscan --url https://example.com
```

To force a scan:

```bash
wpscan --url https://example.com --force
```

Information you may discover:

- WordPress version.
- WordPress installation paths.
- Readme files.
- XML-RPC availability.
- REST API availability.

---

## 4. Enumeration

Enumeration is one of WPScan's most useful features.

Use `-e` or `--enumerate` to specify what to enumerate.

| Enumeration option | Description |
|---|---|
| `u` | User IDs |
| `vp` | Vulnerable plugins |
| `ap` | All plugins |
| `p` | Popular plugins |
| `vt` | Vulnerable themes |
| `at` | All themes |
| `t` | Popular themes |
| `cb` | Config backups |
| `dbe` | Database exports |

Examples:

### Enumerate users

```bash
wpscan --url https://example.com -e u
```

### Enumerate vulnerable plugins

```bash
wpscan --url https://example.com -e vp
```

### Enumerate all plugins

```bash
wpscan --url https://example.com -e ap
```

### Enumerate vulnerable themes

```bash
wpscan --url https://example.com -e vt
```

### Enumerate multiple categories

```bash
wpscan --url https://example.com -e u,vp,vt
```

**Note:** Enumerating all plugins or themes can generate considerably more requests than checking only popular or vulnerable components.

---

## 5. Password Auditing

WPScan can perform password auditing against WordPress accounts using a wordlist.

```bash
wpscan --url https://example.com \
  -U admin \
  -P passwords.txt
```

Options:

| Option | Description |
|---|---|
| `-U` | Username or usernames |
| `-P` | Password wordlist |
| `--password-attack` | Select password attack method |
| `--max-threads` | Maximum number of threads |

Example with multiple usernames:

```bash
wpscan --url https://example.com \
  -U admin,user1,user2 \
  -P passwords.txt
```

Only perform password auditing when explicitly authorized. It can generate authentication attempts and trigger account lockouts or security alerts.

---

## 6. Vulnerability Database

WPScan can use its vulnerability database to identify known vulnerabilities affecting WordPress components.

To provide an API token:

```bash
wpscan --url https://example.com \
  --api-token YOUR_API_TOKEN
```

The API token enables vulnerability data lookups.

Without an API token, some vulnerability information may be unavailable or limited.

---

## 7. Output and Reporting

Save scan results:

```bash
wpscan --url https://example.com -o scan.txt
```

Export results as JSON:

```bash
wpscan --url https://example.com \
  --format json \
  -o scan.json
```

JSON output is useful for parsing results and integrating WPScan into other workflows.

---

## 8. Understanding Scan Results

Pay attention to these elements:

| Finding | Why it matters |
|---|---|
| WordPress version | May identify outdated software |
| User enumeration | Reveals potential account names |
| Plugin versions | May expose vulnerable components |
| Theme versions | May reveal known vulnerabilities |
| XML-RPC | May expose an additional attack surface |
| REST API | May disclose publicly accessible information |
| Backup files | May expose sensitive configuration or data |

A detected version or component is not automatically vulnerable. Verify the affected version range and the conditions required for the vulnerability.

---

## 9. Typical Workflow

A basic authorized WordPress assessment:

1. Identify the WordPress installation.
2. Determine its version.
3. Enumerate users.
4. Enumerate plugins and themes.
5. Check for known vulnerabilities.
6. Review relevant findings manually.
7. Save the scan results.

Example:

```bash
# Basic scan
wpscan --url https://example.com

# Enumerate users and vulnerable components
wpscan --url https://example.com -e u,vp,vt

# Save results
wpscan --url https://example.com \
  -e u,vp,vt \
  -o wpscan-results.txt
```

---

## 10. Quick Reference

| Goal | Command |
|---|---|
| Basic scan | `wpscan --url TARGET` |
| Force scan | `wpscan --url TARGET --force` |
| Enumerate users | `wpscan --url TARGET -e u` |
| Enumerate vulnerable plugins | `wpscan --url TARGET -e vp` |
| Enumerate all plugins | `wpscan --url TARGET -e ap` |
| Enumerate vulnerable themes | `wpscan --url TARGET -e vt` |
| Enumerate multiple categories | `wpscan --url TARGET -e u,vp,vt` |
| Use API token | `wpscan --url TARGET --api-token TOKEN` |
| Save output | `wpscan --url TARGET -o results.txt` |
| JSON output | `wpscan --url TARGET --format json -o results.json` |

**Remember:** WPScan is primarily a WordPress enumeration and vulnerability assessment tool. It helps identify potential weaknesses, but findings should always be validated.
