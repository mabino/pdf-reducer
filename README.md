# PDF Reducer

A powerful and simple bash script to reduce the file size of scanned PDF documents using Ghostscript. It supports batch processing of directories, dry-run mode, grayscale conversion, and timestamp preservation.

## Features

- **Batch Processing:** Reduce all PDFs in a directory and its subdirectories recursively.
- **Grayscale Conversion:** Optional conversion to black and white to save even more space.
- **Quality Presets:** Choose from several resolution presets (screen, ebook, printer, prepress).
- **Dry Run Mode:** See what would happen without modifying any files.
- **Metadata Preservation:** Option to keep original file modification and creation dates.
- **Safe Replacement:** Option to rename original files to `-original.pdf` and keep the original name for the reduced version.
- **Detailed Reporting:** Colorful summary report showing total space saved across all processed files.

## Installation

1.  **Dependencies:** Ensure Ghostscript is installed.
    ```bash
    brew install ghostscript
    ```
2.  **Download:** Download the `pdf-reducer` script.
3.  **Make Executable:**
    ```bash
    chmod +x pdf-reducer
    ```

## Usage

```bash
./pdf-reducer [OPTIONS] <input-file-or-directory>
```

### Options

| Option | Description |
| :--- | :--- |
| `-h, --help` | Show the help message and exit. |
| `-g, --grayscale` | Convert the PDF to black and white (grayscale). |
| `-q, --quality <level>` | Set the output quality/resolution (screen, ebook, printer, prepress). Default is `ebook`. |
| `-o, --output <file>` | Specify the output file name (only for single file input). |
| `-p, --preserve-dates` | Preserve the original modification and creation dates. |
| `-r, --replace` | Rename original with `-original` and keep original name for reduced version. |
| `-d, --dry-run` | Perform a dry run (shows what would happen). |

### Examples

Reduce a single file:
```bash
./pdf-reducer document.pdf
```

Reduce all PDFs in a folder (recursive) and convert to grayscale:
```bash
./pdf-reducer -g /path/to/my/scans/
```

Reduce with "screen" quality and preserve dates:
```bash
./pdf-reducer -q screen -p document.pdf
```

Replace original files in a directory after a dry run verification:
```bash
./pdf-reducer -d -r /path/to/folder/  # Verify first
./pdf-reducer -r /path/to/folder/     # Execute
```

## License

MIT
