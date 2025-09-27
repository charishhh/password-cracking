# Advance Password Cracker

A GUI-based tool for password cracking and Wi-Fi network analysis, built with Python and Tkinter.

## Features
- Scan available Wi-Fi networks
- Brute-force Wi-Fi password cracking (with wordlist or custom charset)
- NTLM hash cracking
- User-friendly interface
- About page

## Requirements
- Python 3.12+
- Required packages: `pywifi`, `Pillow`, `passlib`, `requests`

## Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/charishhh/password-cracking.git
   ```
2. Install dependencies:
   ```sh
   pip install pywifi Pillow passlib requests
   ```

## Usage
Run the main script:
```sh
python Advance-Password-Cracker-main/index.py
```

## Project Structure
```
Advance-Password-Cracker-main/
├── about.html
├── index.py
├── images/
│   ├── background.jpg
│   └── supraja.jpg
```

## Notes
- Ensure you have the required image files in the `images` folder.
- For Wi-Fi cracking, administrative privileges may be required.

## License
This project is for educational purposes only.
