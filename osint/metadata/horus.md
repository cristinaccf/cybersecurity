# 🦅 Horus

Horus is a Python-based toolkit that combines several investigation and information-gathering functions in a single interface.

It includes modules for IP addresses, phone numbers, MAC addresses, EXIF metadata, Shodan, VirusTotal, WiGLE and cryptocurrency information.

## 🔍 Basic Syntax

```bash
python3 horus.py
```

Launch a specific module directly:

```bash
python3 horus.py -MODULE
```

## ⚡ Available OSINT Modules

| Option | Module | Description |
|---|---|---|
| `-shodan` | Shodan | Retrieve information through the Shodan API |
| `-numlook` | Numlook | Look up phone number information |
| `-geolock` | Geolock | IP-related information using Shodan and other APIs |
| `-mactrace` | MAC Trace | Identify a MAC address vendor or device |
| `-vt` | VirusTotal | Check files, URLs and other indicators |
| `-wigle` | WiGLE | Retrieve Wi-Fi and Bluetooth-related information |
| `-exif` | EXIF | Read or remove EXIF metadata |
| `-cryptotrace` | Crypto Trace | Retrieve cryptocurrency transaction and wallet information |
| `-flightinfo` | Flight Info | Flight-related information |
| `-bankindex` | Bank Index | Look up BIN/IIN and banking-related reference information |

## 🧪 Common Commands

### 1. Launch the interactive interface

```bash
python3 horus.py
```

Select a command from the interactive interface.

### 2. Configure API settings

```bash
python3 horus.py -apicon
```

This opens the API configuration functionality.

### 3. Retrieve Shodan information

```bash
python3 horus.py -shodan
```

Requires a configured Shodan API key.

### 4. Investigate phone number information

```bash
python3 horus.py -numlook
```

### 5. Retrieve IP-related information

```bash
python3 horus.py -geolock
```

### 6. Identify a MAC address vendor

```bash
python3 horus.py -mactrace
```

### 7. Check an indicator using VirusTotal

```bash
python3 horus.py -vt
```

### 8. Retrieve Wi-Fi-related information

```bash
python3 horus.py -wigle
```

Requires the relevant API configuration.

### 9. Analyze image metadata

```bash
python3 horus.py -exif
```

## 🧠 Important Notes

- Horus is a collection of modules rather than a single specialized OSINT engine.
- Several functions depend on external APIs.
- API keys may have usage limits or require subscriptions.
- Results depend on the data providers used by each module.
- Phone number and location-related results should not be treated as proof of someone's identity or location.
- Some modules query external services, so they are not necessarily passive.

## ⚡ Quick Reference

```bash
python3 horus.py
python3 horus.py -apicon
python3 horus.py -shodan
python3 horus.py -numlook
python3 horus.py -geolock
python3 horus.py -mactrace
python3 horus.py -vt
python3 horus.py -wigle
python3 horus.py -exif
python3 horus.py -cryptotrace
```

## 🔗 Resources

- [GitHub Repository](https://github.com/6abd/horus)
- [Official Usage Documentation](https://horusdocs.gitbook.io/horus/basics/usage)
