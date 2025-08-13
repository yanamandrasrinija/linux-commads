# Linux Command Practice

This repository contains the outputs and files created while practicing basic Linux commands.

## Steps Performed

### 1. Creating and Renaming Files/Directories
```bash
mkdir test_dir
touch test_dir/example.txt
mv test_dir/example.txt test_dir/renamed_example.txt
```
- Created a directory, an empty file inside it, and renamed the file.

### 2. Viewing File Contents
```bash
cat /etc/passwd
head -n 5 /etc/passwd
tail -n 5 /etc/passwd
```
- Displayed complete content, first 5 lines, and last 5 lines.

### 3. Searching for Patterns
```bash
grep "root" /etc/passwd
```
- Found all lines containing the word "root".

### 4. Zipping and Unzipping
```bash
zip -r test_dir.zip test_dir
unzip test_dir.zip -d unzipped_dir
```
- Compressed and extracted files.

### 5. Downloading Files
```bash
wget https://example.com/sample.txt
```
- Downloaded a file from a URL.

### 6. Changing Permissions
```bash
touch secure.txt
chmod 444 secure.txt
```
- Created a file and made it read-only for everyone.

### 7. Working with Environment Variables
```bash
export MY_VAR="Hello, Linux!"
echo $MY_VAR
```
- Set and displayed an environment variable.

---

## Repository Contents
- `test_dir/` – Contains `renamed_example.txt`
- `test_dir.zip` – Zipped directory
- `unzipped_dir/` – Unzipped version of `test_dir`
- `secure.txt` – Read-only file
- `linux_commands_submission.docx` – Document with commands, explanations, and screenshots

