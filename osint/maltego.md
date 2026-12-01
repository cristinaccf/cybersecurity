# 🧩 Maltego

Maltego is an OSINT and link-analysis platform used to discover, visualize and investigate relationships between entities.

It represents information as a graph, allowing investigators to identify connections between domains, IP addresses, email addresses and other entities.

## 🧠 Core Concepts

| Concept | Description |
|---|---|
| Entity | An object being investigated |
| Transform | An operation that retrieves related information |
| Graph | Visual representation of the investigation |
| Node | An individual entity in the graph |
| Link | A relationship between two entities |
| Data Source | Provider supplying information |

## 🔍 Common Entity Types

| Entity | Example |
|---|---|
| Domain | `example.com` |
| Website | `https://example.com` |
| IP Address | `203.0.113.10` |
| DNS Name | `mail.example.com` |
| Email Address | `admin@example.com` |
| Person | A named individual |
| Company | An organization |
| Phone Number | A telephone number |

## ⚡ Typical Workflow

1. Create a new graph.
2. Drag a starting entity onto the graph.
3. Enter the value to investigate.
4. Right-click the entity.
5. Select **Run Transforms**.
6. Choose the desired Transform.
7. Review the returned entities and relationships.
8. Expand relevant nodes to continue the investigation.

## 🔗 Useful Transform Categories

| Category | Purpose |
|---|---|
| DNS | Discover DNS records |
| Domain | Find related domains and subdomains |
| IP Address | Identify infrastructure information |
| WHOIS | Retrieve registration information |
| Email | Find related information about an email address |
| Website | Investigate website-related information |
| SSL | Explore certificate-related information |

The available Transforms depend on installed integrations, data providers and subscription level.

## 📊 Graph Analysis Tips

- Start with one reliable entity.
- Expand only relevant relationships.
- Look for shared IP addresses and name servers.
- Identify repeated infrastructure patterns.
- Check the original source of important findings.
- Distinguish confirmed relationships from possible associations.
- Add notes to explain why an entity is relevant.

## ⚠️ Important Notes

- A graph connection does not prove common ownership.
- Different Transforms may use different data providers.
- Some operations require API keys.
- Results may contain false positives.
- Some Transforms perform active queries or collect personal information. Review their behavior before running them.

## ⚡ Quick Reference

| Action | How |
|---|---|
| Add entity | Drag from Entity Palette |
| Run Transform | Right-click entity |
| Find Transform | Search in Transform menu |
| Expand investigation | Run additional Transforms |
| Analyze relationships | Inspect graph connections |
| Review evidence | Check source and returned data |

## 🔗 Resources

- [Official Documentation](https://docs.maltego.com/)
- [Your First Graph](https://docs.maltego.com/en/support/solutions/articles/15000008832-your-first-graph)
- [Running Transforms](https://docs.maltego.com/en/support/solutions/articles/15000009613-running-transforms)
