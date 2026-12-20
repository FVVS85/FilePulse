# FilePulse — Advanced File Management Suite

![GUI Framework](https://img.shields.io/badge/GUI-CustomTkinter-00e5e5.svg)
![i18n](https://img.shields.io/badge/languages-ES%20%7C%20EN-ffd700.svg)
![Platform](https://img.shields.io/badge/platform-Windows-blue.svg)

> **[Read in English](README_EN.md)** | **[Leer en Español](README.md)**

**FilePulse** es una suite de escritorio futurista con diseño *Cyberpunk Dark*. Diseñada para automatizar y simplificar la gestión masiva de archivos en Windows mediante un flujo intuitivo, rápido y bilingüe.

---

## Características Principales

- **Renombrador Masivo (*Batch Rename*)**: Renombra secuencias de imágenes o videos agregando prefijos y contadores secuenciales personalizados.
- **Clasificador Inteligente (*Smart Classifier*)**: Organiza archivos automáticamente agrupándolos por **Tipo** (imágenes, videos, documentos) o por **Fecha** (Año/Mes/Día). Soporta modos de *Mover* o *Copiar*.
- **Extractor de Subcarpetas (*Recursive Extractor*)**: Extrae recursivamente todos los archivos ocultos en carpetas anidadas y los mueve o copia a la raíz con manejo inteligente de colisión de nombres.
- **Buscador Avanzado (*Deep Search*)**: Explora directorios buscando por coincidencias de nombre, filtros de fecha (`YYYY-MM-DD`) o categorías de tipo de archivo.
- **Soporte Bilingüe Instantáneo (ES / EN)**: Botón de alternancia en el encabezado que cambia instantáneamente la interfaz y los mensajes de error entre **Español** e **Inglés**.
- **Interfaz Futurista Frameless**: Diseño sin marco tradicional con borde dinámico animado en RGB y posicionamiento centrado inteligente.

---

## Descarga y Uso

1. Ve a la sección de **[Releases / Lanzamientos](../../releases)** del repositorio.
2. Descarga el ejecutable para Windows (`FilePulse.exe`).
3. Ejecuta la aplicación sin necesidad de instalar programas adicionales.

---

## Contacto y Licencias

Para cualquier duda, sugerencia, retroalimentación o adquisición de licencias, puedes contactarme en:
- **Correo electrónico:** [fabio.2vs@gmail.com](mailto:fabio.2vs@gmail.com)

---

## Licencia

Este proyecto está protegido. Todos los derechos reservados.


---

## 🏗️ Arquitectura y Flujo del Sistema (Mermaid)

```mermaid
flowchart LR
    UI["Interfaz Gráfica (interface.py\nCustomTkinter + i18n)"] -->|"Clasificar"| CE["classify_engine.py"]
    UI -->|"Renombrar"| RE["rename_engine.py"]
    UI -->|"Extraer"| EE["extract_engine.py"]
    UI -->|"Buscar"| SE["search_engine.py"]

    CE --> FS["Sistema de Archivos Local"]
    RE --> FS
    EE --> FS
    SE --> FS
```

---

## 📸 Capturas de Pantalla

### Clasificar Archivos (`Classify`)
![Classify](./assets/classify.png)

### Renombrar Archivos (`Rename`)
![Rename](./assets/rename.png)

### Extraer Archivos (`Extract`)
![Extract](./assets/extract.png)

### Buscar Archivos (`Search`)
![Search](./assets/search.png)
