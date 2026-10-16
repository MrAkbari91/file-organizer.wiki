Welcome to **File Organizer**, a lightweight Python utility designed to organize files into separate folders based on their file extensions. It helps keep directories such as Downloads, Desktop, and other workspaces clean and structured.

The tool uses Python's standard library and requires no third-party dependencies.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [File Handling Rules](#file-handling-rules)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

## Overview

File Organizer automates a simple but repetitive task: sorting files into folders according to their extensions.

For example, a directory containing PDF documents, images, and text files can be organized into folders named `pdf`, `jpg`, and `txt`.

### Before

```text
Downloads/
├── report.pdf
├── photo.JPG
├── notes.txt
└── invoice.pdf
```

### After

```text
Downloads/
├── pdf/
│   ├── report.pdf
│   └── invoice.pdf
├── jpg/
│   └── photo.JPG
└── txt/
    └── notes.txt
```

The script moves files rather than copying them, helping create an organized directory structure without maintaining duplicate copies.

## Features

- **Automatic file sorting:** Moves files into folders based on their extensions.
- **Case-insensitive extensions:** Files such as `photo.JPG` and `photo.jpg` use the same `jpg` folder.
- **No external dependencies:** Uses Python's standard library.
- **Custom target directory:** Specify which folder you want to organize.
- **Current-directory support:** Run the script without arguments to organize the current directory.
- **Collision protection:** Skips files when a destination already contains a file with the same name.
- **Hidden-file handling:** Leaves files such as `.gitignore` in place.
- **Subdirectory protection:** Does not recursively organize files inside existing subfolders.
- **Self-protection:** The script does not move itself.

## Requirements

Before using File Organizer, ensure that you have:

- Python 3.6 or later.
- A terminal or command prompt.
- Read and write permissions for the target directory.

No additional Python packages are required.

## Installation

### Option 1: Clone the repository

```bash
git clone https://github.com/MrAkbari91/file-organizer.git
cd file-organizer
```

Check your Python installation:

```bash
python --version
```

On systems where Python is available through `python3`, use:

```bash
python3 --version
```

### Option 2: Download the source

1. Open the [File Organizer repository](https://github.com/MrAkbari91/file-organizer).
2. Select **Code → Download ZIP**.
3. Extract the downloaded archive.
4. Open a terminal in the extracted directory.

## Usage

The main script is `organize_files.py`.

### 1. Organize a specific folder

Run the script with the directory path as an argument:

```bash
python organize_files.py path/to/folder
```

Example on Windows:

```bash
python organize_files.py "C:\Users\YourName\Downloads"
```

Replace `YourName` with your Windows account folder name.

### 2. Organize the current folder

Copy `organize_files.py` into the folder you want to organize, open a terminal in that folder, and run:

```bash
python organize_files.py
```

**Important:** Running the script without an argument inside the cloned repository can move repository files into extension folders. Use a separate target folder when testing.

### 3. Using Python 3 explicitly

On some Linux and macOS systems, the command is:

```bash
python3 organize_files.py path/to/folder
```

## How It Works

The utility follows a simple file-organization process:

1. Reads the target directory.
2. Examines files located directly inside that directory.
3. Identifies each file's extension.
4. Converts the extension to lowercase.
5. Creates or uses a folder corresponding to that extension.
6. Moves the file into its destination folder.
7. Skips files that have no recognized extension or would conflict with an existing destination filename.

For example:

| Original File | Destination Folder |
|---|---|
| `report.pdf` | `pdf/` |
| `photo.JPG` | `jpg/` |
| `notes.txt` | `txt/` |
| `archive.ZIP` | `zip/` |

The destination folders are based on file extensions, not on the actual content of the files.

## File Handling Rules

Understanding these rules helps prevent unexpected results.

### Extension normalization

Extensions are converted to lowercase. Therefore, `PHOTO.JPG` and `photo.jpg` are organized under the same extension folder.

### Files without extensions

Files without an extension are left in their original location.

### Hidden files

Hidden files such as `.gitignore` are left in place rather than being categorized as files with an extension.

### Existing subfolders

The utility processes files directly inside the selected directory. It does not recursively scan or reorganize files within existing subfolders.

### Duplicate filenames

If a destination already contains a file with the same name, the incoming file is skipped rather than overwriting the existing file.

### Script protection

The script does not move `organize_files.py` itself.

## Examples

### Example 1: Organizing Downloads

Command:

```bash
python organize_files.py "C:\Users\YourName\Downloads"
```

Possible result:

```text
Downloads/
├── pdf/
├── jpg/
├── png/
├── docx/
├── txt/
└── zip/
```

Only folders corresponding to extensions found in the target directory need to be created.

### Example 2: Organizing project files

Suppose a separate working folder contains:

```text
MyFiles/
├── notes.txt
├── report.pdf
└── logo.png
```

After running the script against `MyFiles`, the files are grouped by extension into their respective folders.

**Recommendation:** Test the script on a temporary folder containing sample files before organizing important personal or work directories.

## Troubleshooting

### Python command is not recognized

Python may not be installed or added to your system's PATH.

Try:

```bash
python --version
```

On Windows, you can also try:

```bash
py --version
```

Install Python if necessary and ensure that the executable is accessible from your terminal.

### Permission denied

The current user may not have permission to modify the selected directory. Choose a directory where you have appropriate read and write permissions.

### Files are not being organized

Check that:

- The target directory exists.
- The command points to the intended folder.
- The files are directly inside the target directory.
- The files have extensions that the script can identify.
- Destination files with the same names are not already present.

### Files remain in the original directory

Files without extensions, hidden files such as `.gitignore`, and files skipped because of filename conflicts are intentionally left in place.

### Repository files moved unexpectedly

If the script was run without arguments from the repository directory, it may have organized repository files. Avoid running it that way when working on the source code. Restore the repository from version control if necessary, taking care not to discard unrelated work.

## Limitations

The current implementation is intentionally lightweight.

- It organizes files by extension only.
- It does not recursively process nested directories.
- It does not overwrite conflicting destination files.
- It does not organize files without extensions.
- It does not classify files by their content.
- It does not provide a graphical user interface.
- It does not provide a preview or dry-run mode documented in the current usage instructions.

These limitations keep the utility simple and predictable.

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make a focused change.
4. Test your changes using a temporary directory and sample files.
5. Submit a pull request with a clear description of the change.

When contributing, preserve existing safeguards such as skipping filename conflicts and avoiding moving the script itself.

## License

Please refer to the repository's license file, if present, for the applicable permissions and restrictions.

## Author

**Dhruv Akbari**

GitHub: [@MrAkbari91](https://github.com/MrAkbari91)

Project: [File Organizer](https://github.com/MrAkbari91/file-organizer)

---

*File Organizer is a simple utility for making everyday file management easier. Suggestions and improvements that make it safer, clearer, and more useful are welcome.*