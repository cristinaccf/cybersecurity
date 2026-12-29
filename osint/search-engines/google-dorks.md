# 🔎 Google Dorks

Google Dorking (also known as Google Hacking) is an OSINT technique that uses advanced Google search operators to find specific information indexed by the search engine.

It can help identify exposed documents, login pages, directory listings, configuration files and other publicly indexed resources.

> **Note:** Google Dorks do not bypass authentication or access controls. They only help locate content that Google has indexed.

## 🎯 Common Google Search Operators

| Operator | Description | Example |
|---|---|---|
| `site:` | Restricts results to a domain or website | `site:example.com` |
| `filetype:` | Searches for a specific file extension | `filetype:pdf` |
| `intitle:` | Searches for words in page titles | `intitle:"index of"` |
| `inurl:` | Searches for words in URLs | `inurl:login` |
| `intext:` | Searches for words in page content | `intext:"confidential"` |
| `cache:` | Historical cached-page operator, now generally unavailable | `cache:example.com` |
| `link:` | Finds pages that link to a specific webpage | `link:example.com` |
| `related:` | Finds websites related to a specific webpage | `related:example.com` |
| `info:` | Provides a summary of information about a webpage | `info:example.com` |
| `define:` | Provides definitions of a word or phrase | `define:phishing` |
| `numrange:` | Searches for numbers within a specific range | `site:example.com numrange:1000-2000` |
| `OR` | Searches for either term | `admin OR login` |
| `-` | Excludes a term | `site:example.com -www` |
| `""` | Searches for an exact phrase | `"password reset"` |

## 🧪 Practical Examples

### 1. Find PDF documents
```text
site:example.com filetype:pdf
```

### 2. Find login pages
```text
site:example.com inurl:login
```

### 3. Find publicly indexed directory listings
```text
site:example.com intitle:"index of"
```

### 4. Search for specific technologies
```text
site:example.com intext:"Powered by WordPress"
```

### 5. Find documents containing a particular phrase
```text
site:example.com filetype:docx "annual report"
```

## ⚙️ Useful Combinations

Operators can be combined to narrow down search results:

```text
site:example.com filetype:xlsx
site:example.com intitle:"index of" "backup"
site:example.com inurl:admin
site:example.com filetype:txt
```

## ⚠️ Limitations and Considerations

- Google only returns content it has indexed.
- Search results may be outdated or incomplete.
- Some content may be inaccessible despite appearing in search results.
- Search operators can change or stop working.
- Finding sensitive information does not authorize accessing, downloading or using it.

## ⚡ Quick Reference

| Goal | Query |
|---|---|
| Search a domain | `site:example.com` |
| Find PDF files | `filetype:pdf` |
| Find login pages | `inurl:login` |
| Find directory listings | `intitle:"index of"` |
| Search exact phrases | `"exact phrase"` |
| Exclude results | `-keyword` |

## 🔗 Resources

- [Google Search Help](https://support.google.com/websearch/)
- [Google Advanced Search](https://www.google.com/advanced_search)
- [Exploit Database - Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database)
