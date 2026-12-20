# FilePulse — Advanced File Management Suite

![GUI Framework](https://img.shields.io/badge/GUI-CustomTkinter-00e5e5.svg)
![i18n](https://img.shields.io/badge/languages-ES%20%7C%20EN-ffd700.svg)
![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)

> **[Read in English](README_EN.md)** | **[Leer en Español](README.md)**

**FilePulse** is a futuristic desktop suite with a *Cyberpunk Dark* design. Designed to automate and simplify bulk file management on Windows through a fast, intuitive, and bilingual workflow.

---

## Key Features

- **Batch Rename**: Rename image or video sequences by adding custom prefixes and sequential counters.
- **Smart Classifier**: Automatically organize files by **Type** (images, videos, documents) or by **Date** (Year/Month/Day). Supports *Move* or *Copy* modes.
- **Recursive Extractor**: Extract all files hidden inside nested folders recursively and move or copy them to the root directory with smart collision management.
- **Deep Search**: Explore directories searching by name pattern, date range (`YYYY-MM-DD`), or file type categories.
- **Instant Bilingual Support (ES / EN)**: Header toggle button that instantly switches the user interface and error feedback between **Spanish** and **English**.
- **Futuristic Frameless UI**: Custom frameless window design with dynamic RGB animated borders and smart window centering.

---

## Download & Usage

1. Go to the **[Releases](../../releases)** section of this repository.
2. Download the Windows executable (`FilePulse.exe`).
3. Run the application directly with no additional installation required.

---

## Contact & Licensing

For any questions, feedback, inquiries, or licensing, feel free to contact me:
- **Email:** [fabio.2vs@gmail.com](mailto:fabio.2vs@gmail.com)

---

## License

All rights reserved.


---

## 🏗️ System Architecture & Flow (Mermaid)

```mermaid
flowchart LR
    UI["Graphical Interface (interface.py\nCustomTkinter + i18n)"] -->|"Classify"| CE["classify_engine.py"]
    UI -->|"Rename"| RE["rename_engine.py"]
    UI -->|"Extract"| EE["extract_engine.py"]
    UI -->|"Search"| SE["search_engine.py"]

    CE --> FS["Local File System"]
    RE --> FS
    EE --> FS
    SE --> FS
```

---

## 📸 Screenshots

### Classify Files
![Classify](./assets/classify.png)

### Rename Files
![Rename](./assets/rename.png)

### Extract Files
![Extract](./assets/extract.png)

### Search Files
![Search](./assets/search.png)
