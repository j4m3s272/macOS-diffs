# macOS-diffs

A comprehensive collection of binary differences between consecutive macOS Universal releases, documenting changes in kernel extensions (KEXTs), dynamic libraries (DYLIBs), and Mach-O executables across multiple versions.

## Quick Links

- [26.0 → 26.1 Comparison](26_0_25A354__vs_26_1_25B78/README.md) (25A354 → 25B78)
- [26.1 → 26.2 Comparison](26_1_25B78__vs_26_2_25C56/README.md) (25B78 → 25C56)
- [26.2 → 26.3 Comparison](26_2_25C56__vs_26_3_25D125/README.md) (25C56 → 25D125)

## Overview

This repository contains detailed analysis and documentation of the differences between consecutive macOS versions for Apple Silicon Macs (Universal). Each version comparison includes:

- **Kernel changes** - Version information and build details
- **Kernel extensions** - New, removed, and updated KEXTs with detailed binary diffs
- **Dynamic libraries** - Changes to system frameworks and libraries (DYLIBs)
- **Mach-O executables** - Changes to binary executables and system tools

## Repository Structure

```
│
├── 26_1_25B78__vs_26_2_25C56/   # macOS 26.1 → 26.2
│   ├── README.md
│   ├── DYLIBS/
│   ├── KEXTS/
│   └── MACHOS/
│
├── 26_2_25C56__vs_26_3_25D125/  # macOS 26.2 → 26.3
│   ├── README.md
│   ├── DYLIBS/
│   ├── KEXTS/
│   └── MACHOS/
│
├── LICENSE
└── README.md
```

### Easy Access

| Version               | Build           | Link                                |
| --------------------- | --------------- | ----------------------------------- |
| 26.0 → 26.1          | 25A354 → 25B78 | [📁 View](26_0_25A354__vs_26_1_25B78/) |
| 26.1 → 26.2          | 25B78 → 25C56  | [📁 View](26_1_25B78__vs_26_2_25C56/)  |
| 26.2 → 26.3          | 25C56 → 25D125 | [📁 View](26_2_25C56__vs_26_3_25D125/) |
| │   ├── README.md |                 |                                     |
| │   ├── DYLIBS/   |                 |                                     |
| │   ├── KEXTS/    |                 |                                     |
| │   └── MACHOS/   |                 |                                     |
| └── LICENSE        |                 |                                     |


## Versions Covered

### macOS 26.0 (Build 25A354) vs 26.1 (Build 25B78)
Contains analysis of all changes between the initial release and the first major update
- [View detailed comparison →](26_0_25A354__vs_26_1_25B78/README.md)

### macOS 26.1 (Build 25B78) vs 26.2 (Build 25C56)
Documents updates and improvements in the second major release
- [View detailed comparison →](26_1_25B78__vs_26_2_25C56/README.md)

### macOS 26.2 (Build 25C56) vs 26.3 (Build 25D125)
Comparison of the latest available updates

- [View detailed comparison →](26_2_25C56__vs_26_3_25D125/README.md)

## Content Details

Each version comparison directory contains:

### README.md
Overview of changes including:
- Kernel version and build information
- Summary of new, removed, and updated components
- Detailed lists of all modifications

### DYLIBS/
Markdown files documenting changes to dynamic libraries, including:
- Framework updates (AppKit, SwiftUI, etc.)
- System library modifications
- Symbol additions and removals
- API changes

### KEXTS/
Analysis of kernel extension changes:
- Device drivers
- System services
- Hardware interfaces
- Binary diff details

### MACHOS/
Documentation of executable changes:
- System utilities
- Command-line tools
- Daemon processes
- Binary modifications

## How to Use

1. Navigate to the version comparison directory you're interested in
2. Read the README.md for a summary of changes
3. Examine specific component changes in DYLIBS, KEXTS, or MACHOS directories
4. Each markdown file contains detailed information about what changed, including binary differences where applicable

## Use Cases

- **Security research** - Track security patches and system hardening measures
- **Reverse engineering** - Study how Apple evolves system components
- **Development** - Understand framework and API changes between releases
- **System analysis** - Investigate driver and kernel extension modifications
- **Version compatibility** - Identify breaking changes between versions

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

James Hartman

## Contributing

This repository contains automatically generated diffs. For corrections or suggestions, please open an issue.

---

**Last Updated:** February 2026  
**Data Source:** Universal Mac IPSW files