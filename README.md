![version](https://img.shields.io/badge/version-0.1.1-blue)

# Content Notes CLI

A simple Bash CLI tool to store notes about watched content — **anime, animation, serials, movies, and documentaries.**
Data is stored locally in a JSON file and can be exported to a readable text file.

## Features

- 📂 Categories: anime, animation, serials, movie, documentary

- 📝 Add content records interactively

- 📋 List all saved records

- 📤 Export records to a text file

- 💾 Data stored in JSON format

- 🖥️ Works entirely in the terminal

## Requirements

- **Bash 4+**

- **jq** (for JSON processing)

Install jq if needed:

```bash
# Ubuntu / Debian
sudo apt install jq

# Arch
sudo pacman -S jq

# macOS (Homebrew)
brew install jq
```

## Installation

1. Clone or download the script:

```bash
git clone <repo-url>
cd <repo>
```
2. Make the script executable:

```bash
chmod +x content
```
3. (Optional) Move it to a directory in your `PATH`:

```bash
mv content ~/.local/bin/content
```
Now you can run it from anywhere:
```bash
content
```

## Data Storage

All records are stored in:

```bash
~/Documents/movies-serials-anime.json
```

Example record:
```json
{
  "category": "serials",
  "name": "A Knight of the Seven Kingdoms",
  "year": "2026"
}
```

## Usage
### Show intro
```bash
content
```

### Add a new record
```bash
content add
```

You will be prompted to:
1. Select a category
2. Enter a name (required)
3. Enter a year (optional)

### List saved records
```bash
content list
```
Example output:
```text
1. [serials] A Knight of the Seven Kingdoms (2026)
2. [anime] Frieren: Beyond Journey’s End (N/A)
```

### Export records
```bash
content export
```

* You can enter a custom path
* If you just press **Enter**, the file will be saved to:
`~/Desktop/content-notes`


Example export format:

```text
Content Notes Export
====================
Category: serials
Name: A Knight of the Seven Kingdoms
Year: 2026
```

### Help
```bash
content --help
```

## Error Handling
- Empty name → error
- Invalid year (not 4 digits) → error
- Empty database → No results available

## Roadmap / Ideas
- Filter list by category
- Edit / delete records
- Non-interactive mode (`--category`, `--name`, `--year`)
- Colored output
- Sorting by year or category
- Timestamped exports

## License

MIT — use it, modify it, break it, improve it 😉