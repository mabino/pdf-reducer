# PDF Reducer

A simple bash script to reduce the file size of scanned PDF documents using Ghostscript. Supports batch processing and timestamp preservation.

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
