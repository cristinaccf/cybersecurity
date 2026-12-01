# 🧅 TorBot

TorBot is an OSINT crawler designed to explore websites hosted on the Tor network (.onion). It follows links, collects page information and builds a visual representation of the relationships between discovered pages.

It can also crawl regular websites.

## 🔍 Basic Syntax

```bash
python3 main.py -u URL [OPTIONS]
```

## ⚡ Common Options

| Option | Description |
|---|---|
| `-u`, `--url` | URL to crawl |
| `--depth` | Maximum crawling depth (default: 1) |
| `-i`, `--info` | Display basic information about the target |
| `--save` | Save results (`tree` or `json`) |
| `--visualize` | Display results (`tree`, `json` or `table`) |
| `--host` | SOCKS5 proxy host |
| `--port` | SOCKS5 proxy port |
| `-q`, `--quiet` | Suppress header and IP address output |
| `-v` | Enable debug logging |
| `--version` | Display version |
| `--update` | Update TorBot |
| `--disable-socks5` | Disable SOCKS5 proxy usage |
| `-h`, `--help` | Display help |

## 🧪 Common Commands

### 1. Display help

```bash
python3 main.py --help
```

### 2. Check target information

```bash
python3 main.py -u http://example.onion --info
```

### 3. Crawl a website

```bash
python3 main.py -u http://example.onion
```

### 4. Set crawling depth

```bash
python3 main.py -u http://example.onion --depth 2
```

The depth determines how many link-following levels are explored from the starting URL.

### 5. Display results as a tree

```bash
python3 main.py -u http://example.onion --visualize tree
```

### 6. Display results as a table

```bash
python3 main.py -u http://example.onion --visualize table
```

### 7. Save results as JSON

```bash
python3 main.py -u http://example.onion --save json
```

### 8. Save and visualize results

```bash
python3 main.py -u http://example.onion \
--depth 2 \
--visualize tree \
--save json
```

### 9. Enable debug output

```bash
python3 main.py -u http://example.onion -v
```

## 🧠 Understanding the Results

TorBot can collect:

| Finding | Description |
|---|---|
| URLs | Links discovered during crawling |
| Page titles | Titles of discovered pages |
| Hostnames | Hostnames associated with links |
| Descriptions | Short descriptions when available |
| Link relationships | Connections between discovered pages |
| Live status | Whether a link appears reachable |

## ⚙️ Tor SOCKS5 Configuration

TorBot uses a local SOCKS5 proxy by default:

```text
127.0.0.1:9050
```

The default port is commonly used by the Tor service.

Check whether the local Tor service is running:

```bash
sudo systemctl status tor
```

Remember that TorBot's SOCKS5 configuration is separate from the proxy settings in Firefox.

## ⚠️ Important Notes

- TorBot is a crawler, not a search engine.
- It follows links and makes requests to discovered pages.
- Crawling is active interaction with the websites, not purely passive OSINT.
- Increasing the depth can significantly increase the number of requests.
- Not every onion service is accessible or operational.
- A link being reachable does not mean its content is safe or legitimate.
- Use only authorized or lawful research targets.

## ⚡ Quick Reference

```bash
python3 main.py --help
python3 main.py -u URL --info
python3 main.py -u URL --depth 2
python3 main.py -u URL --visualize tree
python3 main.py -u URL --visualize table
python3 main.py -u URL --save json
python3 main.py -u URL --depth 2 --visualize tree --save json
python3 main.py -u URL -v
```

## 🔗 Resources

- [GitHub Repository](https://github.com/TorBotTech/Tor_Bot)
