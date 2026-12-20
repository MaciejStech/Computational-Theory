# SHA-256

This project is an assessment for Computational Theory 2026 with Ian McLoughlin, ATU Galway created by Maciej Stech (G00428784). It implements the SHA-256 hash function from the
Secure Hash Standard (FIPS 180-4) using Python and NumPy.

All work is completed in problems.ipyb and is broken down through 6 problems:

1. Representing SHA-256 Data
2. SHA-256 Bitwise Operations
3. Generating the SHA-256 Constants
4. Padding and Parsing Messages
5. The SHA-256 Compression Function
6. Complete SHA-256

## Running the project

Requires Python 3.12+ (Version tested)

```bash
git clone https://github.com/MaciejStech/Computational-Theory.git
cd Computational-Theory
pip install -r requirements.txt
jupyter notebook problems.ipynb
```

If you hit a WinError 2 problem use the following steps
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook problems.ipynb
```
