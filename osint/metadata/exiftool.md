# 🖼️ ExifTool

ExifTool is a command-line utility used to read, write and edit metadata in images, documents, audio files, videos and many other formats.

It is particularly useful in OSINT investigations because files may contain information about their creation, device, software, timestamps and geographical location.

## 🔍 Basic Syntax

```bash
exiftool [OPTIONS] FILE
```

## 📋 Common Metadata Fields

| Metadata | Description |
|---|---|
| Make | Camera or device manufacturer |
| Model | Device model |
| DateTimeOriginal | Original capture date and time |
| CreateDate | File creation date recorded in metadata |
| Software | Software used to edit or process the file |
| GPSLatitude | GPS latitude |
| GPSLongitude | GPS longitude |
| Artist | Creator or author |
| Copyright | Copyright information |
| ImageSize | Image dimensions |

## ⚡ Common Commands

### 1. Extract all metadata

```bash
exiftool image.jpg
```

### 2. Display duplicate and unknown tags

```bash
exiftool -a -u image.jpg
```

- `-a`: Display duplicate tags.
- `-u`: Display unknown tags.

### 3. Display metadata group names

```bash
exiftool -G image.jpg
```

### 4. Display tag names instead of descriptions

```bash
exiftool -s image.jpg
```

### 5. Display GPS information

```bash
exiftool -gps:all image.jpg
```

### 6. Extract specific metadata fields

```bash
exiftool -Make -Model -DateTimeOriginal image.jpg
```

### 7. Display image dimensions

```bash
exiftool -ImageWidth -ImageHeight image.jpg
```

### 8. Export metadata as JSON

```bash
exiftool -json image.jpg
```

### 9. Export metadata as CSV

```bash
exiftool -csv image.jpg
```

## 📂 Working with Multiple Files

### 1. Analyze all supported files in a directory

```bash
exiftool /path/to/directory/
```

### 2. Analyze files recursively

```bash
exiftool -r /path/to/directory/
```

### 3. Analyze only JPEG files

```bash
exiftool -ext jpg /path/to/directory/
```

### 4. Export metadata from a directory

```bash
exiftool -r -json /path/to/directory/ > metadata.json
```

## 🗺️ GPS Metadata

Images may contain GPS coordinates that reveal where a photograph was taken.

Extract GPS coordinates:

```bash
exiftool -GPSLatitude -GPSLongitude image.jpg
```

Extract coordinates in decimal format:

```bash
exiftool -n -GPSLatitude -GPSLongitude image.jpg
```

The `-n` option disables the usual conversion into human-readable values and displays numerical values instead.

## 🛠️ Additional Useful Options

| Option | Description |
|---|---|
| `-a` | Show duplicate tags |
| `-u` | Show unknown tags |
| `-G` | Show metadata group names |
| `-s` | Show tag names |
| `-n` | Display numerical values |
| `-r` | Process directories recursively |
| `-ext` | Filter by file extension |
| `-json` | Export results as JSON |
| `-csv` | Export results as CSV |
| `-ver` | Display ExifTool version |
| `-h` | Display help |

## ✏️ Modifying Metadata

ExifTool can also modify or remove metadata.

### 1. Remove all writable metadata

```bash
exiftool -all= image.jpg
```

By default, ExifTool creates a backup named `image.jpg_original`.

### 2. Remove GPS information only

```bash
exiftool -gps:all= image.jpg
```

### 3. Write a new comment

```bash
exiftool -Comment="Example comment" image.jpg
```

**Important:** These commands modify the file. Always work on a copy if you need to preserve the original evidence.

## 🧠 OSINT Investigation Tips

When analyzing an image, look for:

- Device manufacturer and model.
- Original capture date and time.
- GPS coordinates.
- Editing software.
- Copyright and author information.
- Embedded thumbnails.
- Differences between metadata timestamps.

Metadata can be missing, modified or deliberately falsified. Never assume that a timestamp or GPS coordinate is authentic without corroborating it.

## ⚡ Quick Reference

```bash
exiftool image.jpg
exiftool -a -u image.jpg
exiftool -G image.jpg
exiftool -s image.jpg
exiftool -gps:all image.jpg
exiftool -Make -Model -DateTimeOriginal image.jpg
exiftool -n -GPSLatitude -GPSLongitude image.jpg
exiftool -json image.jpg
exiftool -r /path/to/directory/
exiftool -all= image.jpg
```

## 🔗 Resources

- [Official Website](https://exiftool.org/)
- [Official Documentation](https://exiftool.org/exiftool_pod.html)
- [GitHub Repository](https://github.com/exiftool/exiftool)
